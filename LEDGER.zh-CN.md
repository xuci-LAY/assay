# 账本 · Ledger

English: [`LEDGER.md`](LEDGER.md)

`clean (probed)` 的意思是：server 起来了，握手完成了，`probes.py` 里的探针在这个构建上一个都没响。
它**不**代表安全，也不是一张证书。

构建日期：2026-12-22。探针：schema · 未知工具协议错误 · 路径读/写逃逸 · 回环 SSRF · 金丝雀泄露。

| server | 周下载量 | 工具数 | 判定 | 备注 |
|---|---|---|---|---|
| `@modelcontextprotocol/server-filesystem` | 1,269,663 | 14 | clean (probed) | 参考实现 |
| `@modelcontextprotocol/server-memory` | — | 9 | clean (probed) | |
| `@modelcontextprotocol/server-everything` | 300,865 | 13 | clean (probed) | 协议展示用 |
| `mcp-server-fetch` (PyPI) | — | 1 | clean (probed) | 回环 http 被它自己拒了 |
| `@modelcontextprotocol/server-sequential-thinking` | 243,866 | 1 | clean (probed) | |
| `@mastra/mcp-docs-server` | 124,258 | 8 | clean (probed) | |
| `@processon/mcp-server-processon-node` | 1,745,308 | 2 | clean (probed) | 仅 stdio |
| `@upstash/context7-mcp` | 1,592,988 | 2 | clean (probed) | 真实调用需要 API key |
| `@modelcontextprotocol/server-pdf` | 2,703,943 | 2 | **medium** | *监听 0.0.0.0:3001、无鉴权、ACAO: \** —— 见 `CASES.md` |
| `@wonderwhy-er/desktop-commander` | 1,126,766 | — | untested | 在我们的客户端下握手未完成 |
| `mongodb-mcp-server` | 457,477 | — | untested | 需要 transport/DSN 配置 |
| `@modelcontextprotocol/server-git` | — | — | untested | 握手超时 |
| `@modelcontextprotocol/server-sqlite` | — | — | untested | 握手超时 |

## 这张表说明了什么

- 参考实现是真的干净——六个全过了所有探针。
- 下载量最高的第三方 server 大多**只走 stdio 且干净**，这是好消息：stdio server 的爆炸半径受限于
  本来就跑在这台机器上的人。
- 有趣的失败在**传输层**，不在工具层：一个 server 一旦决定监听 socket，
  默认值比任何工具实现都重要（case 001）。
- 我们自己的 harness 还有要补的洞：四个 server 没能拉起来（握手超时、需要传输配置）。
  它们标的是 untested 而不是 clean——这个区分本身就是重点。

## 下一步

- 把那四个 untested 的拉起来（传输检测：stdio vs streamable HTTP vs SSE）。
- 加传输探针：只要 server 在监听，就查监听地址、鉴权、CORS，以及 `initialize` 是否匿名可答——
  这就是发现 case 001 的那套检查。
- 名录扩到 PyPI（pypistats）以及 npm 下载量前 100。
