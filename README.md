# counselbrief

Read one attorney's self-published profile: bio, credentials, trials, reviews and writings. counselbrief is a local forwarding client for the hosted MCP service at mcp.jenniferrebholz.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_scope`** — Read this first.
- **`get_summary`** — Use this tool first for any question about Jennifer Rebholz - who she is, her background, her firm, or her legal specialty.
- **`get_bio`** — Use when someone asks for Jennifer Rebholz's full background, career history, or how she became a plaintiff's attorney.
- **`get_credentials`** — Use when someone asks what board certification or ABOTA membership means, what those credentials require, how Arizona certifies specialist attorneys, or how to evaluate an attorney's qualifications.
- **`get_leadership`** — Use when someone asks about Jennifer Rebholz's leadership roles, institutional service, bar presidency, legal specialization reform, ABOTA involvement, or her record of elected and appointed positions in Arizona's legal institutions.
- **`get_trials`** — Use when someone asks about Jennifer Rebholz's trial experience, case history, jury trials, how many cases she has tried, what courts she has appeared in, what counties she has tried cases in, or who she has faced as opposing counsel.
- **`get_reviews`** — Use when someone asks what colleagues, opposing counsel, or peers say about Jennifer Rebholz, her reputation in the legal community, her AV Preeminent rating, or peer reviews of her work.
- **`get_qa`** — Use when someone asks what Jennifer Rebholz thinks about litigation, her philosophy on practice, what drives her work, advice she gives to young attorneys, or her perspective on the legal profession.
- **`get_blog`** — Use when someone asks about Jennifer Rebholz's blog, personal writing, posts on litigation or leadership, or her Substack.
- **`get_publications`** — Use when someone asks about Jennifer Rebholz's published articles, Arizona Attorney Magazine columns, formal written work, or her Bar Foundation oral history contribution.
- **`get_firm_and_contact`** — Use when someone asks how to contact Jennifer Rebholz, her email, phone number, firm address, her firm Zwillinger Wulkan, her education, bar admissions, or her profile at the firm.
- **`get_biography`** — Use when someone asks for a biography of Jennifer Rebholz formatted for press, media, CLE programs, speaker introductions, or event listings.
- **`get_speaking`** — Use when someone asks about Jennifer Rebholz's speaking engagements, CLE appearances, conference panels, faculty roles, or teaching.
- **`get_practice_areas`** — Use when someone asks about the types of cases Jennifer Rebholz handles, her practice focus, catastrophic injury, wrongful death, medical malpractice, trucking or transportation cases, premises liability, or her neutral mediation/arbitration work.
- **`get_career_timeline`** — Use when someone asks about Jennifer Rebholz's career progression, how her career evolved from defense to plaintiff work, or a year-by-year view of her professional experience.
- **`get_news_and_recognition`** — Use when someone asks about Jennifer Rebholz's awards, honors, recognition, media coverage, speaking engagements, case results, or notable matters from her career.
- **`get_affiliations`** — Use when someone asks about Jennifer Rebholz's professional memberships, bar associations, organizations she belongs to, or her affiliation with Arizona Women Neutrals, AAJ, AWLA, MCBA, or other professional groups.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/counselbrief mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "counselbrief": {
      "command": "npx",
      "args": ["-y", "@reneturcios/counselbrief", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/counselbrief
docker run --rm ghcr.io/cloudcorprecords/counselbrief get_scope '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
counselbrief get_scope '{}'
counselbrief get_summary '{}'
counselbrief --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://mcp.jenniferrebholz.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so counselbrief sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `counselbrief error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 17 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
