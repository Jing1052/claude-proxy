# claude-proxy

把 `claude -p`（Claude Code CLI）包装成 Anthropic API 兼容的 HTTP endpoint。

走 Claude 订阅额度，不花 API 钱。

## 原理

```
你的应用  →  HTTP POST /v1/messages  →  claude-proxy  →  spawn claude -p  →  流式返回
```

- 接收标准 Anthropic Messages API 格式的请求（`messages` 数组 + `system` + `model`）
- 把 messages 拼成文本传给 `claude -p --output-format stream-json --include-partial-messages`
- 解析 stream-json 输出，转成 Anthropic SSE 格式（`content_block_start/delta/stop`）流回去
- 你的应用以为在调 Anthropic API，实际走的是本机 Claude Code 的订阅

## 使用

```bash
node proxy.mjs
# 默认端口 8792
```

环境变量：

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `PROXY_PORT` | `8792` | 监听端口 |
| `PROXY_AUTH_TOKEN` | 空 | 鉴权 token，为空则不鉴权 |
| `CLAUDE_CWD` | `./` | claude -p 的工作目录（会读取该目录下的 CLAUDE.md） |
| `CACHE_PROXY_URL` | 空 | 把 spawn 出来的 `claude -p` 的上游流量指向一个缓存代理（见下）。为空 = 直连 Anthropic，不改行为 |

## 省额度：接缓存代理（命中提示缓存 + 1 小时 TTL）

如果觉得额度烧得快，问题不在 claude-proxy 这层——它只是把 messages 拼成文本喂给 `claude -p`。**真正发给 Anthropic 的请求、以及上面的 `cache_control` 缓存标记，是 `claude -p`（Claude Code CLI）自己打的**，claude-proxy 碰不到。

Claude Code 每次请求的前缀（system prompt + 工具定义）本该被提示缓存命中，但 CC 自带一些不稳定因素（版本指纹、工具排序、session 身份）会让前缀每次都变，导致缓存 miss、重复付全价 input。另外默认缓存 TTL 只有 5 分钟，聊天里两轮之间隔久一点就过期。

解法：在 `claude -p` 和 Anthropic 之间插一层缓存代理 [`claude-code-cache-fix`](https://github.com/cnighswonger/claude-code-cache-fix)。它把前缀归一化（命中率 82%→95%），并默认把 `cache_control` 的 TTL 打成 **1 小时**（`CACHE_FIX_TTL_MAIN` / `CACHE_FIX_TTL_SUBAGENT` 默认 `1h`）。

```bash
# 1. 起 cache-fix 代理（默认 127.0.0.1:9801，默认就是 1h TTL）
npm install -g claude-code-cache-fix
node "$(npm root -g)/claude-code-cache-fix/proxy/server.mjs" &

# 2. 起 claude-proxy，把上游指向 cache-fix
CACHE_PROXY_URL=http://127.0.0.1:9801 node proxy.mjs
```

这样每个 spawn 出来的 `claude -p` 都会带 `ANTHROPIC_BASE_URL=http://127.0.0.1:9801`，走缓存代理。想调回 5 分钟就在起 cache-fix 时设 `CACHE_FIX_TTL_MAIN=5m`。

## 接入方式

### 同一台 VPS

如果你的 API 网关和 claude-proxy 跑在同一台机器上，直接用 localhost：

```
endpoint: http://127.0.0.1:8792
```

不需要反代、不需要 nginx、不需要域名。

### 跨服务器

如果网关在另一台机器上，需要通过 nginx 反代暴露到公网：

```nginx
location /proxy/ {
    proxy_pass http://127.0.0.1:8792/;
    proxy_buffering off;
    proxy_read_timeout 300s;
}
```

然后网关的 endpoint 指向 `https://你的域名/proxy`。

请求格式跟 Anthropic 官方 API 完全一致，支持流式（`stream: true`）和非流式。

## 注意

- 需要本机已登录 Claude Code（`claude /login`）
- 每次请求 spawn 一个新的 `claude -p` 进程，有几秒冷启动延迟
- 走的是你的 Max 订阅额度，不额外计费
- `claude -p` 自带工具能力（Bash/Read/Write 等），proxy 不干涉

## 相关项目

- [claude-p-save-tokens](https://github.com/sanqianzilanyue-commits/claude-p-save-tokens) — 扒光工具省额度（约2.7万→几百token），订阅也能命中提示缓存。同一作者的省token方案
- [claude-p-thinking-stream](https://github.com/sanqianzilanyue-commits/claude-p-thinking-stream) — 把 claude -p 的思维链接进网页做成流式
