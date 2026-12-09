# PrivCo Data — Claude Code plugin

One-step install of the **PrivCo MCP server** (20 tools for private-company
search, profiles, financials, funding, deals, and contacts) together with the
**PrivCo search skill** that teaches Claude the non-obvious filter semantics
and multi-tool workflows.

## Install (Claude Code)

```
/plugin marketplace add privco/privco-claude-plugin
/plugin install privco-data@privco
```

When you enable the plugin, Claude Code prompts for your **PrivCo API key**
(masked; stored in your system keychain, never written to config files).
Contact <sales@privco.com> if you don't have one.

That's it — the MCP server runs on demand via `npx privco-data-mcp@1.9.13` (pinned), and the
skill auto-activates on PrivCo-flavored requests ("find companies that…",
"look up <company> in PrivCo", "valuations for…").

Non-interactive (scripts / CI):

```bash
claude plugin marketplace add privco/privco-claude-plugin
claude plugin install privco-data@privco
```

Requires Node.js ≥ 18 (for the npm-hosted MCP server).

## What's inside

| Component | What it gives you |
|---|---|
| `.mcp.json` | Registers the [`privco-data-mcp`](https://www.npmjs.com/package/privco-data-mcp) stdio MCP server (20 tools), keyed by your API key |
| `skills/privco-mcp-search/` | The [PrivCo search skill](https://github.com/privco/privco-mcp-search-skill): tool inventory, filter gotchas, and standard workflows. The deep per-tool reference and guided prompts (including the company-intelligence dashboard) ship inside the MCP server itself, as `privco://docs/*` resources and built-in prompts |

## Prefer the hosted connector instead?

If you'd rather not run anything locally, PrivCo also hosts a **remote MCP
connector** at `https://mcp.privco.com/mcp` (OAuth sign-in with your PrivCo
account — no API key). It works in claude.ai, Claude Desktop, Claude Code,
and ChatGPT. See the skill's
[INSTALL.md](https://github.com/privco/privco-mcp-search-skill/blob/main/INSTALL.md)
for per-client steps. Use one or the other — both expose the same 20 tools.

Note for claude.ai / Claude Desktop **chat** users: plugins there carry only
the bundled skill (local MCP servers don't run in chat) — pair the skill with
the remote connector.

## People and contact data: sources, legal basis, opt-out

Some tools (`company_contact`, `investor_contact`, `people`, `people_search`
and the contacts in `profile`) return named people's business contact
details: work email, work phone and LinkedIn URL, with name and job title.

- **Where it comes from.** Public sources (company websites, regulatory
  filings, press releases and news), professional networking platforms,
  and licensed third-party business-data providers and partners. PrivCo
  verifies and corrects records with its own research.
- **Legal basis.** PrivCo holds business contact data about people in their
  professional role, to provide business-to-business company and deal
  research. In the US, PrivCo operates as a registered data broker and
  honors the opt-out and deletion rights of state privacy laws (including
  the CCPA, the California Delete Act and Texas data broker law). For people
  in the EU and UK, the basis is PrivCo's legitimate interest in providing
  that business information (GDPR Art. 6(1)(f)).
- **How a listed person opts out.** Use the form at
  <https://www.privco.com/privacy-policy/remove>, e-mail
  <privacy@privco.com>, or call 1-877-977-4826 (toll-free). We stop selling
  or sharing your details on an opt-out, and delete them on a delete
  request. Details: <https://www.privco.com/ccpa> and the
  [privacy policy](https://www.privco.com/privacy-policy).

If you use these tools, you are responsible for contacting people lawfully
(for example CAN-SPAM, TCPA, GDPR and CCPA).

## Maintenance

The skill content under `skills/privco-mcp-search/` mirrors the
[`privco-mcp-search-skill`](https://github.com/privco/privco-mcp-search-skill)
repo — that repo is the source of truth; sync it here when it changes and
bump `version` in `.claude-plugin/plugin.json` so installed copies update.
When `privco-data-mcp` ships a new npm version, update the pinned version in
`.mcp.json` (the directory refuses `@latest`) in the same change.

## License

[MIT](./LICENSE)
