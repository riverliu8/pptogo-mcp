# MCP Directory Submission

Materials + checklist for listing the PPToGo MCP server in public MCP catalogs.

## Server facts (copy/paste)

- **Name**: PPToGo MCP Server
- **Registry name**: `com.pptogo/pptogo`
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

Listed as `com.pptogo/pptogo`. The namespace is proven by a TXT record on the
**apex** of pptogo.com (not a subdomain):

    v=MCPv1; k=ed25519; p=<public key>

A company-domain namespace was chosen over `io.github.riverliu8/*` because this
server asks agents to transact: a listing that reads as a personal GitHub
project undercuts that. The trade-off is that GitHub OIDC can no longer sign for
the name, so CI authenticates by DNS instead and needs the private key in the
`MCP_REGISTRY_DNS_KEY` repo secret.

Publishing is automatic — `.github/workflows/publish-mcp.yml` runs on any change
to `server.json`. To publish by hand:

1. Install `mcp-publisher` (see <https://github.com/modelcontextprotocol/registry>).
2. `mcp-publisher login dns --domain pptogo.com --private-key <hex seed>`
3. `mcp-publisher publish`

The registry refuses two servers sharing one remote URL, so the previous
`io.github.riverliu8/pptogo-mcp` entry had to be deprecated before this one
could be published.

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
