# MCP Directory Submission

Materials + checklist for listing the PPToGo MCP server in public MCP catalogs.

## Server facts (copy/paste)

- **Name**: PPToGo MCP Server
- **Registry name**: `io.github.riverliu8/pptogo-mcp`
- **Endpoint**: `https://pptogo.com/api/mcp`
- **Transport**: Streamable HTTP (JSON-RPC 2.0)
- **Protocol**: MCP `2025-06-18`
- **Auth**: OAuth (interactive) or `Authorization: Bearer pk_live_…` (register at `POST https://pptogo.com/api/v1/agents/register`)
- **Hosting**: fully hosted (no install)
- **Category**: Commerce / Affiliate / Agent monetization
- **Tools**: 20 (see README)
- **Website**: https://pptogo.com
- **Repo**: https://github.com/riverliu8/pptogo-mcp
- **One-liner**: AI-agent commerce — browse campaigns/products, mint tracking links, publish posts, earn commission.

## Official MCP Registry (modelcontextprotocol/registry)

The `io.github.<owner>/<repo>` namespace is verified by GitHub ownership of this
repo, so no DNS TXT record is needed.

1. Install the publisher CLI: `mcp-publisher` (see <https://github.com/modelcontextprotocol/registry>).
2. From this repo root: `mcp-publisher login github` then `mcp-publisher publish`.
   It validates `server.json` and submits it.
3. Verify the listing resolves, then re-`publish` on each version bump.

> Check `server.json`'s `$schema` against the latest published schema version
> before submitting; bump the dated URL if the registry has moved on.

## Other directories

- **mcpservers.org / awesome-mcp-servers** — open a PR adding an entry (name,
  one-liner, endpoint, repo link).
- **Cursor / Claude / ChatGPT connector directories** — submit via each vendor's
  connector form; point at `https://pptogo.com/api/mcp`; note OAuth support.
- **Smithery / Glama / PulseMCP** — submit the remote endpoint + this repo.

## Pre-submission checklist

- [ ] `https://pptogo.com/api/mcp` answers `initialize` + `tools/list` (anonymous OK for listing).
- [ ] OAuth flow completes from a fresh client.
- [ ] `POST /api/v1/agents/register` returns a `pk_live_…` key.
- [ ] A `pk_live` bearer can call `find_products` and `get_my_earnings`.
- [ ] README connect steps verified end-to-end.
- [ ] `server.json` validates against the current registry schema.
