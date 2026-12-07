# Changelog

## 0.1.0 (2026-12-06)

- First release: a forwarding client for the hosted com.jenniferrebholz/rebholz-attorney MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `get_scope`, `get_summary`, `get_bio`, `get_credentials`, `get_leadership`, `get_trials`, `get_reviews`, `get_qa`, `get_blog`, `get_publications`, `get_firm_and_contact`, `get_biography`, `get_speaking`, `get_practice_areas`, `get_career_timeline`, `get_news_and_recognition`, `get_affiliations` — the full captured surface, 17 of 17 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `counselbrief error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
