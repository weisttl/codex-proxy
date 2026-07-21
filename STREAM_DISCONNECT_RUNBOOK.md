# codex-proxy 断流问题处理说明

更新时间：2026-07-17 15:35 CST

本文档记录当前服务器上 `codex-proxy`、`new-api`、Cloudflare Tunnel 的部署关系，以及针对：

```text
stream disconnected before completion: stream closed before response.completed
```

做过的代码修改、上线方式、验证命令和回滚方式。

## 1. 当前链路

当前主要请求链路：

```text
Codex 客户端
  -> tokenplan.udtp.org
  -> Cloudflare Tunnel
  -> new-api:3000
  -> http://codex-proxy:8080
  -> OpenAI / ChatGPT Codex 上游
```

控制台链路：

```text
浏览器
  -> console.udtp.org
  -> Cloudflare Tunnel
  -> codex-proxy:8080
```

当前 Docker 网络关系：

```text
new-api                      -> codex-proxy_default, new-api_new-api-network
codex-proxy-codex-proxy-1    -> codex-proxy_default
codex-proxy-cloudflared-1    -> codex-proxy_default
cloudflared-new-api          -> host network
```

注意：

- `codex-proxy` 的 8080 端口没有直接发布到公网。
- `codex-proxy:8080` 只给 Docker 网络内的 `new-api` 和 Cloudflare Tunnel 使用。
- `1455` 端口仍按当前 compose 配置发布。

## 2. 问题背景

之前经常出现：

```text
stream disconnected before completion: stream closed before response.completed
```

从现象看，重启服务后短时间恢复，说明不是单纯鉴权错误，更像是下面几类问题叠加：

1. `previous_response_id` 指向的上游 response 状态变旧或不可用。
2. proxy 自动推断 implicit resume，把完整历史请求优化成 `previous_response_id + continuation`，但长会话 / 多 tool-call / 大 payload 下更容易触发上游 WebSocket 半途关闭。
3. WebSocket 已打开，但没有收到最终 `response.completed` 就关闭。
4. new-api 到 codex-proxy 的流式转发本身是正常的，但上游提前关闭会被客户端表现为 stream disconnected。

## 3. 这次代码改动

本次修改目标：降低 `previous_response_id` / implicit resume 引发的断流概率。

### 3.1 增加 implicit resume 保守策略

新增配置。注意：当前生产默认已经把 `implicit_resume.enabled` 设为 `false`，下面的 conservative 参数是保留给后续重新开启 implicit resume 时使用的保护阈值。

```yaml
implicit_resume:
  enabled: false
  conservative:
    enabled: true
    max_input_items: 80
    max_payload_bytes: 180000
    max_continuation_items: 40
    max_tool_results: 8
    max_inline_function_calls: 8
```

含义：

- 只限制 proxy 自动推断出来的 implicit resume。
- 不禁用客户端显式传入的 `previous_response_id`。
- 当 `implicit_resume.enabled=true` 且请求过大或 tool-call 过多时，不再自动走 `previous_response_id + continuation`，而是完整历史重放。
- 当前生产默认 `implicit_resume.enabled=false`，所以 proxy 不会自动推断 implicit resume；显式客户端 `previous_response_id` 仍会被保留。

触发时日志类似：

```text
隐式续链跳过：conservative_input_items:110>80，使用完整历史重放以降低 previous_response_id/WebSocket 断流风险
```

### 3.2 WebSocket previous_response_id 断流后自动恢复

新增识别逻辑：

```text
websocket failed while using previous_response_id
websocket closed before terminal event
```

当请求带有 `previous_response_id` 且触发上述 WebSocket transport 错误时，proxy 会：

1. 同一个账号重试一次。
2. 去掉 `previous_response_id`。
3. 去掉 `turnState`。
4. 使用完整历史重放。

这类恢复日志里会出现：

```text
previous_response WebSocket transport failed
stripping and retrying same account
```

### 3.3 保留原有 tool-call 安全保护

原有保护仍然优先：

- `missing_tool_calls`
- `unanswered_tool_calls`
- `self_contained_replay`

也就是说，新保守策略不会绕过 tool-call 一致性检查。

### 3.4 第二轮修复：普通全量请求不再走 WebSocket

2026-07-17 15:03 CST 左右再次出现：

```text
stream disconnected before completion: stream closed before response.completed
```

复盘日志后确认，这次不是 `previous_response_id` 本身的问题。关键日志形态是：

```text
prev=implicit:... resume=off:conservative_...
prev=implicit:... resume=off:self_contained_replay
WebSocket closed. Code: 1006
premature stream close before terminal event
```

含义：

- implicit resume 已经被跳过；
- 请求实际上是完整历史重放；
- 但因为入口路由默认把 `useWebSocket=true`，完整历史请求仍然走了 WebSocket；
- 上游 WebSocket 在没有 `response.completed` 的情况下 `code=1006` 关闭。

因此第二轮代码修复改为更直接的传输策略：

```text
只有请求实际携带 previous_response_id 时才启用 WebSocket。
没有 previous_response_id 的普通完整历史请求统一走 HTTP SSE。
```

具体行为：

- `/v1/responses`：只有 body 里有 `previous_response_id` 时才设置 `useWebSocket=true`。
- `/v1/messages`：只有翻译后的 Codex 请求里有 `previous_response_id` 时才设置 `useWebSocket=true`。
- 当 stale / WS transport / unanswered function_call 恢复路径 strip 掉 `previous_response_id` 后，同时设置 `useWebSocket=false`，确保重放请求不会再次走 WebSocket。

这轮修复后，日志判断方式：

```text
prev=none
prev=implicit:... resume=off:...
```

这类请求后面不应再出现新的：

```text
WS-Open
```

除非该请求真正使用了 `previous_response_id` 或 implicit resume 被激活为 `resume=on`。

### 3.5 第三轮修复：生产默认关闭 proxy 自动 implicit resume

2026-07-17 15:17 CST 左右再次出现小请求断流/失败。关键日志形态：

```text
prev=implicit:... resume=on
code=previous_response_not_found
```

结论：

- 大请求已经被 conservative 策略挡住；
- 普通完整历史请求已经不再主动走 WebSocket；
- 但小请求仍可能被 proxy 自动优化为 implicit resume；
- 上游返回 `previous_response_not_found`，说明 proxy 保存的 response id 对当前上游状态已经不可用。

因此最终生产策略调整为：

```yaml
implicit_resume:
  enabled: false
```

效果：

- proxy 不再自动把完整历史请求改写成 `previous_response_id + continuation`。
- 客户端显式传入的 `previous_response_id` 不受影响。
- 代价是 payload 更大，但能显著降低 proxy 自动续链导致的 stale id / WebSocket 断流概率。

验证日志中应看到：

```text
resume=off:implicit_resume_disabled
```

## 4. 服务器部署方式

服务器运行目录：

```text
/root/codex-proxy
```

源码同步目录：

```text
/root/codex-proxy-src
```

当前 compose 仍使用官方/上游镜像：

```yaml
image: ghcr.io/icebear0828/codex-proxy:latest
```

但通过只读挂载覆盖运行代码：

```yaml
volumes:
  - ./data:/app/data
  - ./config:/app/config
  - /root/codex-proxy-src/dist:/app/dist:ro
```

这样做的原因：

- 保留镜像内 Linux native 依赖和运行环境。
- 不需要在服务器上长时间 `docker build`。
- 本地编译后的 `dist` 可以直接覆盖容器运行代码。

本次尝试过服务器直接 `docker build`，但 SSH 会话在 build 启动时被远端关闭，没有留下构建进程。因此最终采用 `dist overlay` 部署。

## 5. 已生成备份

本次操作生成过以下备份：

```text
/root/codex-proxy/docker-compose.yml.bak.local-build-20260717045801
/root/codex-proxy/docker-compose.yml.bak.dist-overlay-20260717050017
/root/codex-proxy/config/default.yaml.bak.implicit-resume-20260717045801
```

如需回滚 compose，可优先使用：

```bash
cd /root/codex-proxy
cp docker-compose.yml.bak.dist-overlay-20260717050017 docker-compose.yml
docker compose up -d codex-proxy
```

如需回滚配置：

```bash
cd /root/codex-proxy
cp config/default.yaml.bak.implicit-resume-20260717045801 config/default.yaml
docker compose restart codex-proxy
```

## 6. 常用检查命令

### 6.1 查看容器状态

```bash
cd /root/codex-proxy
docker compose ps
```

正常应看到：

```text
codex-proxy-codex-proxy-1    Up ... healthy
codex-proxy-cloudflared-1    Up
cloudflared-new-api          Up
```

### 6.2 确认 8080 没有发布到公网

```bash
docker ps --format '{{.Names}} {{.Ports}}' | grep codex-proxy-codex-proxy
```

正常应该看到：

```text
8080/tcp
```

不应该看到：

```text
0.0.0.0:8080->8080
```

### 6.3 确认新代码挂载生效

```bash
docker inspect -f '{{range .Mounts}}{{println .Source "->" .Destination .Mode}}{{end}}' codex-proxy-codex-proxy-1
```

应看到：

```text
/root/codex-proxy-src/dist -> /app/dist ro
```

也可以检查代码关键字：

```bash
docker exec codex-proxy-codex-proxy-1 sh -lc \
  'grep -R "previous_response_ws_transport\|isPreviousResponseWebSocketTransportError" -n /app/dist | head'
```

### 6.4 检查 new-api 到 codex-proxy 内网访问

```bash
docker exec new-api sh -lc \
  '(wget -qSO- --timeout=5 http://codex-proxy:8080/ 2>&1 || true) | head -30'
```

正常应返回 `HTTP/1.1 200 OK`。

### 6.5 检查域名访问

```bash
curl -sS -o /dev/null -w 'console %{http_code} %{time_starttransfer}\n' https://console.udtp.org/
curl -sS -o /dev/null -w 'tokenplan %{http_code} %{time_starttransfer}\n' https://tokenplan.udtp.org/
```

正常应返回：

```text
console 200 ...
tokenplan 200 ...
```

## 7. 断流排查命令

不要先盲目重启。重启会直接切断正在进行的 stream，客户端也可能表现为：

```text
stream disconnected before completion: stream closed before response.completed
```

先抓关键日志。

### 7.1 codex-proxy 关键日志

```bash
cd /root/codex-proxy
docker compose logs --since=30m codex-proxy 2>&1 | \
  grep -Ei '隐式续链|previous_response|websocket|response.completed|stream closed|disconnected|premature|conservative_'
```

重点看：

```text
隐式续链跳过：conservative_...
previous_response WebSocket transport failed
stripping and retrying same account
response.completed
WebSocket closed. Code: 1000
stream closed before response.completed
```

判断方式：

- 出现 `conservative_...` 且随后有 `response.completed`：新策略生效，属于正常恢复。
- 出现 `previous_response WebSocket transport failed` 且随后成功：自动去 id 重试生效。
- 仍出现 `stream closed before response.completed`：需要继续定位是否为上游/Cloudflare/new-api 超时，或是否运行中的配置/代码没有生效。

当前生产默认关闭 implicit resume 后，还应重点确认：

```text
resume=off:implicit_resume_disabled
```

如果仍出现新的：

```text
resume=on
previous_response_not_found
```

说明运行中的配置或代码没有生效，需要检查 `config/default.yaml`、`dist` 挂载和容器启动时间。

### 7.2 new-api 关键日志

```bash
docker logs --since=30m new-api 2>&1 | \
  grep -Ei 'stream|disconnect|response.completed|timeout|eof|reset|error|scanner_error|unexpected EOF'
```

注意：

```text
stream ended: reason=eof
stream_status: status=ok
```

这通常表示正常结束，不是错误。

真正需要关注的是：

```text
disconnect
timeout
reset
error
scanner_error
unexpected EOF
```

以及是否没有对应的 `status=ok`。

如果 `new-api` 日志在 `codex-proxy` 重启时间点出现：

```text
scanner error: unexpected EOF
stream ended: reason=scanner_error
```

这通常表示上游容器重启/连接被关闭导致当前 stream 被动中断。处理方式是确认是否刚执行过：

```bash
docker compose restart codex-proxy
```

不要把这类中断误判成 previous_response_id 逻辑复发。

## 8. 调参建议

当前生产默认策略：

```yaml
implicit_resume:
  enabled: false
  conservative:
    enabled: true
    max_input_items: 80
    max_payload_bytes: 180000
    max_continuation_items: 40
    max_tool_results: 8
    max_inline_function_calls: 8
```

这是当前最稳妥的配置：不使用 proxy 自动 implicit resume，只保留客户端显式 `previous_response_id`。

如果后续为了节省 payload / 提升缓存收益，需要重新开启 implicit resume，可以改成：

```yaml
implicit_resume:
  enabled: true
  conservative:
    enabled: true
    max_input_items: 50
    max_payload_bytes: 120000
    max_continuation_items: 25
    max_tool_results: 5
    max_inline_function_calls: 5
```

修改后重启：

```bash
cd /root/codex-proxy
docker compose restart codex-proxy
```

如果重新开启后又不稳定，改回：

```yaml
implicit_resume:
  enabled: false
```

代价：

- 请求 payload 变大。
- 上游 token / cache 行为可能变化。
- 但能最大限度避免 proxy 自动推断 `previous_response_id` 引发的问题。当前生产已经采用这个策略。

## 9. 本地更新代码后的上线流程

在本地项目目录：

```bash
cd /Users/shaowei/dev/llm/codex-proxy
npx --yes -p typescript tsc --noEmit
node node_modules/vitest/vitest.mjs run \
  tests/unit/routes/shared/proxy-handler-implicit-resume.test.ts \
  tests/unit/routes/shared/proxy-session-context.test.ts \
  tests/unit/routes/shared/proxy-implicit-resume-lifecycle.test.ts \
  tests/unit/routes/shared/proxy-retry-classifier.test.ts \
  tests/unit/routes/shared/proxy-retry-recovery.test.ts \
  tests/unit/routes/responses-optional-instructions.test.ts \
  tests/unit/routes/upstream-auth-bypass.test.ts \
  tests/unit/config-schema.test.ts \
  tests/integration/proxy-handler-recovery.test.ts \
  tests/integration/proxy-handler.test.ts
npx --yes -p typescript tsc
rsync -az --delete dist/ root@139.180.222.31:/root/codex-proxy-src/dist/
ssh root@139.180.222.31 'cd /root/codex-proxy && docker compose restart codex-proxy'
```

重启后检查：

```bash
ssh root@139.180.222.31 'cd /root/codex-proxy && docker compose ps codex-proxy'
```

## 10. 注意事项

1. 不要把 8080 直接暴露到公网，否则会绕过 Cloudflare Tunnel 的保护。
2. 不要在日志或文档中保存账号、API Key、Tunnel Token。
3. 如果需要修改 Cloudflare Tunnel token，优先改 `.env`，不要写进 compose 明文。
4. 如果需要完全回到官方镜像代码，删除 compose 中的 `/root/codex-proxy-src/dist:/app/dist:ro` 挂载并重启即可。
5. 当前方案是运行时代码覆盖，不是重新构建镜像；如果未来官方镜像目录结构变化，需要重新确认 `/app/dist` 是否仍是运行入口。
