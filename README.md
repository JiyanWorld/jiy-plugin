# Jiy

Official plugin for [Jiy](https://jiy.app), the AI bookkeeping platform for Dutch ZZP businesses.

Jiy helps with invoices, missing documents, unmatched bank payments, and quarterly BTW (VAT) summaries. This plugin connects an assistant to the user's own Jiy workspace through Jiy's remote MCP server.

## Connect

1. Install the Jiy plugin.
2. When prompted, sign in to Jiy and approve access. The connection uses OAuth 2.0 with PKCE and dynamic client registration. No API key or token is stored in this repository.
3. Ask about invoices, missing documents, unmatched payments, or a BTW quarter.

MCP endpoint: `https://jiy.app/mcp` (Streamable HTTP)

OAuth discovery:

- Protected resource metadata: `https://jiy.app/.well-known/oauth-protected-resource`
- Authorization server metadata: `https://jiy.app/.well-known/oauth-authorization-server`

Scopes:

- `read`: read invoices, unmatched payments, missing documents, and the BTW summary.
- `propose`: create a pending invoice proposal. A person must approve it in Jiy.

## Components

| Component | Path | Purpose |
| --- | --- | --- |
| MCP server | `mcp.json` | Remote OAuth server at `https://jiy.app/mcp` |
| Skill | `skills/jiy-bookkeeping/SKILL.md` | How to use the Jiy tools safely |
| Logo | `assets/logo.png` | Jiy app icon |

### MCP tools

| Tool | Access | Purpose |
| --- | --- | --- |
| `get_btw_summary` | Read | Read-only BTW estimate for full calendar quarters |
| `list_invoices` | Read | List purchase and sales invoices |
| `list_missing_documents` | Read | List missing invoices, pending document reviews, and unmatched payments that still need a document |
| `list_unmatched_payments` | Read | List unmatched, non-private bank or payment rows |
| `save_invoice` | Propose | Create one pending invoice proposal for human approval, or return an existing matching record |

The MCP server does not file tax returns, pay bills, or post entries to the ledger.

## Privacy and security

- Each user authorizes their own Jiy account. The plugin repository contains no credentials.
- Read tools return bookkeeping fields, not raw email contents, attachments, or bank account details.
- `save_invoice` only creates a proposal. Approval stays with the user in Jiy.
- Trust and safety information: [https://jiy.app/trust/](https://jiy.app/trust/)

## Support

See [https://jiy.app/trust/](https://jiy.app/trust/) for how to contact Jiy.

## License

MIT. See [LICENSE](LICENSE).
