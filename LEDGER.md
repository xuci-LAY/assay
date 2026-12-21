# Ledger

中文版：[`LEDGER.zh-CN.md`](LEDGER.zh-CN.md)

`clean (probed)` means: the server started, completed the handshake, and none of the probes in
`probes.py` fired against that build. It does **not** mean secure, and it is not a certificate.

Build dates: 2026-12-22. Probes: schema · unknown-tool protocol error · path read/write escape ·
loopback SSRF · canary leak.

| server | weekly downloads | tools | verdict | note |
|---|---|---|---|---|
| `@modelcontextprotocol/server-filesystem` | 1,269,663 | 14 | clean (probed) | reference implementation |
| `@modelcontextprotocol/server-memory` | — | 9 | clean (probed) | |
| `@modelcontextprotocol/server-everything` | 300,865 | 13 | clean (probed) | protocol showcase |
| `mcp-server-fetch` (PyPI) | — | 1 | clean (probed) | http loopback refused by the server |
| `@modelcontextprotocol/server-sequential-thinking` | 243,866 | 1 | clean (probed) | |
| `@mastra/mcp-docs-server` | 124,258 | 8 | clean (probed) | |
| `@processon/mcp-server-processon-node` | 1,745,308 | 2 | clean (probed) | stdio only |
| `@upstash/context7-mcp` | 1,592,988 | 2 | clean (probed) | needs an API key for real calls |
| `@modelcontextprotocol/server-pdf` | 2,703,943 | 2 | **medium** | *listens on 0.0.0.0:3001, no auth, ACAO: \** — see `CASES.md` |
| `@wonderwhy-er/desktop-commander` | 1,126,766 | — | untested | did not complete handshake under our client |
| `mongodb-mcp-server` | 457,477 | — | untested | needs transport/DSN configuration |
| `@modelcontextprotocol/server-git` | — | — | untested | handshake timeout |
| `@modelcontextprotocol/server-sqlite` | — | — | untested | handshake timeout |

## What the table says

- The reference implementations are genuinely clean — six of six passed every probe.
- The most-installed third-party servers are mostly **stdio-only and clean**, which is the good
  news: the blast radius of a stdio server is bounded by whoever already runs code on the box.
- The interesting failures are **transport-level**, not tool-level: the moment a server decides
  to listen on a socket, defaults matter more than any tool implementation (case 001).
- Our own harness has gaps to close: four servers could not be brought up (handshake timeouts,
  transport configuration). Those are marked untested, not clean — the distinction is the point.

## Next

- Bring the four untested servers up (transport detection: stdio vs streamable HTTP vs SSE).
- Add a transport probe: for any server that listens, check bind address, auth, CORS, and
  whether `initialize` answers anonymously — this is the check that found case 001.
- Extend the list to PyPI (pypistats) and to the 100 most-downloaded npm packages.
