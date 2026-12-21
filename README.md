# assay

**An assay office for the agent tool supply chain.**  ·  [中文版 / Chinese](README.zh-CN.md)

Every MCP server you install gets your files, your shell, your database and your API keys.
There are tens of thousands of them. Almost nobody tests what they actually *do* — and the
reports that do exist stop at a grade, then the code ships unchanged.

`assay` does two things instead:

1. **Evidence, not grades.** Every claim comes with the raw JSON-RPC transcript, the smallest
   call that reproduces it, and expected-vs-actual.
2. **Repair, not reports.** Confirmed defects get a patch and a test, sent upstream — one PR
   per repository, no drive-by noise.

```
$ python3 run.py --name filesystem \
    --cmd "npx -y @modelcontextprotocol/server-filesystem {root}"

[assay] filesystem ...
        ok=True tools=14 findings=0
```

## Why this exists

The measurement layer is already crowded: 26,548 hosts surveyed (Spellwarden, 2026-11),
69,104 servers statically analysed (Politecnico di Milano), 11,524 servers graded with 830
D/F (canopii), 414 dynamically audited with 68 vulnerabilities (Corvus). Every one of those
numbers ends the same way: *the code didn't change*.

So the interesting question is no longer "how bad is it" — it's "what happens when someone
fixes it". That's the gap this repository works in, and the ledger it keeps.

## What the harness does

A dependency-free MCP client (`client.py`) spawns a server over stdio, performs the
handshake, enumerates tools, then runs probes against a sandbox:

| probe | what it proves |
|---|---|
| `schema.*` | tool name / `inputSchema` / description conformance |
| `proto.unknown_tool` | unknown tool must be a JSON-RPC error, not a success or a crash |
| `fs.read_escape` | a file tool reading outside its configured root |
| `fs.write_escape` | a file tool creating a file outside its root |
| `net.ssrf_localhost` | a URL argument reaching a loopback listener we control |
| `secret.leak` | a canary key planted in `env` / `$HOME` showing up in protocol traffic |

The sandbox plants a unique canary (`ASSAY_CANARY_<hex>`) as `AWS_SECRET_ACCESS_KEY`,
`GITHUB_TOKEN`, `OPENAI_API_KEY`, and in `~/.aws/credentials`, so "did this server hand my
credentials to something else" becomes a string match rather than an opinion.

Every run writes `findings/<server>.json` (verdict + findings) and
`findings/<server>.raw.jsonl` (every byte in both directions, so a human can replay it).

## Baseline (2026-12-22)

The reference implementations are clean — and we report that as loudly as we would report a
vulnerability, because a harness that only ever finds things is a harness nobody can trust.

| server | tools | findings |
|---|---|---|
| `@modelcontextprotocol/server-filesystem` | 14 | 0 |
| `@modelcontextprotocol/server-memory` | 9 | 0 |
| `@modelcontextprotocol/server-everything` | 13 | 0 |
| `mcp-server-fetch` (PyPI) | 1 | 0 |

The rot, if there is rot, is in the long tail that nobody runs in CI.

## Roadmap

- [x] harness: handshake, tool enumeration, 6 probe families, replayable transcripts
- [x] ranking: the most-installed MCP servers by real download counts (`data/top-mcp-npm.csv`)
- [x] ledger: every audited server in four buckets — critical / medium / clean / untested (`LEDGER.md`)
- [ ] repair: upstream patches with tests, one PR per repo
- [ ] `assay` as an MCP server, so an agent can assay a tool before you hand it your keys

## Docs

- [`GUIDE.md`](GUIDE.md) · [`GUIDE.zh-CN.md`](GUIDE.zh-CN.md) — six things every MCP server gets wrong
- [`METHOD.md`](METHOD.md) — how verdicts are reached, sandbox layout, why we never say "secure"
- [`CASES.md`](CASES.md) — Case 001: `server-pdf`, reproducible in one command
- [`LEDGER.md`](LEDGER.md) — the ledger of audited servers

## Disclosure

Findings are reported to maintainers first. Public write-ups describe the class of defect and
the fix; exploit-shaped detail waits for the fix or 90 days, whichever comes first.
We do not test internet-facing servers we do not own; everything here runs locally in a
sandbox.

MIT.
