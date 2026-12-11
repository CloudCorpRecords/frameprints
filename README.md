# frameprints

Framed-print catalogue search, print options, policies and price quotes, rebuilt. frameprints is a local forwarding client for the hosted MCP service at frameanyphoto.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_works`** — Search works by title, artist, series, NASA ID, or keywords. Required: `query`.
- **`get_work`** — Return one work by id, title, accession number, or NASA ID. Required: `query`.
- **`list_series`** — List collection rows and how many works each contains.
- **`get_policies`** — Store policies as JSON: shipping (free, US only, 14–21 days), returns (30-day money back by mail; buyer pays return shipping), payment (Stripe Checkout), sales tax, and contact.
- **`get_print_options`** — Sizes, frames, and prices the site offers for one work. Required: `work`.
- **`quote_order`** — Price a framed print: unit price, subtotal, shipping, and total before tax, with a summary of the store policies. Required: `work`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/frameprints mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "frameprints": {
      "command": "npx",
      "args": ["-y", "@reneturcios/frameprints", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/frameprints
docker run --rm ghcr.io/cloudcorprecords/frameprints search_works '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
frameprints search_works '{"query":"test query"}'
frameprints get_work '{"query":"test query"}'
frameprints --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `FRAMEPRINTS_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://frameanyphoto.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so frameprints sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `frameprints error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 6 tools.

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
