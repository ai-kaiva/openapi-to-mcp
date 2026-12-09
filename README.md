# Kaiva Bridge · OpenAPI to MCP Server

> Part of [Kaiva Bridge](https://github.com/ai-kaiva/bridge): one product, one CLI (`npx @kaiva/cli`). This repo holds only the OpenAPI and GraphQL docs; the product, its issues and everything else are at [ai-kaiva/bridge](https://github.com/ai-kaiva/bridge).

Convert an OpenAPI 3, Swagger or GraphQL API into a managed MCP server that Claude, ChatGPT, Cursor, VS Code, Codex and any other AI client can use. A public spec works with no account.

## Create an MCP server from an API

Give Kaiva Bridge an OpenAPI 3 or Swagger spec and it hosts an MCP server with one tool per operation, keeping the
spec's descriptions and parameter rules. A GraphQL API works too: each query becomes a tool. Your API's credentials
stay with Bridge; your AI client only gets the tools.

### Try it with no account

For a public API spec, one command gives you a live MCP server, a key for that one server and a claim link:

```bash
npx @kaiva/cli bridge try --openapi https://petstore3.swagger.io/api/v3/openapi.json
```

`--openapi` also takes a link to the API's docs page (Redoc, Scalar or Swagger UI): Bridge follows it to the spec.
Add `--json` for one JSON object with `mcpUrl`, `apiKey`, `claimUrl`, `expiresAt` and `tools`.

A server made this way offers only the spec's GET operations, accepts no credentials, and lasts 72 hours or 500
calls. Open the claim link to keep it in your workspace at the same address, under your plan.

Without the CLI, the same thing over HTTP:

```bash
curl -s https://api.kaiv.ai/api/bridge/claimable \
  -H "Content-Type: application/json" \
  -d '{"specUrl": "https://petstore3.swagger.io/api/v3/openapi.json"}'
```

### Create one in your workspace

Sign in once, then push the spec. `--read-only` switches on only the operations that read (GET); the others stay
off until you choose them.

```bash
npx @kaiva/cli login
npx @kaiva/cli bridge push my-api --openapi https://api.example.com/openapi.json --read-only
# → LIVE  https://api.kaiv.ai/api/bridge/mcp/my-api-a1b2c3d4
```

A spec with no public URL: upload or paste it in the console, send it as text over the
[Management API](#kaiva-bridge-management-api) (`sourceContent` with `apiBase`), or try it with no account:

```bash
npx @kaiva/cli bridge try --spec-file ./openapi.yaml
```

A GraphQL API (its queries become tools; mutations are not offered):

```bash
npx @kaiva/cli bridge push countries --graphql https://countries.trevorblades.com/graphql
```

In the console, choose New server → API and link the spec by URL, paste it, or upload the file.

Running `push` again with the same name updates that server from its source and keeps the tools you chose.

### Your API's credentials

Add a bearer token, a username and password, or an API key sent as a header or a query parameter. It is stored
encrypted and sent only to your API, never to an AI client. In the console: the server's Source tab. Over the
[Management API](#kaiva-bridge-management-api), the `auth` field:

```json
{ "type": "bearer", "token": "..." }
{ "type": "basic", "username": "...", "password": "..." }
{ "type": "header", "name": "X-API-Key", "value": "..." }
{ "type": "query", "name": "api_key", "value": "..." }
```

### Which tools are on

New tools start switched off. `--read-only` switches on the ones that read. Switch others on in the console
(Servers → the server → Tools), or with the Management API:

```bash
curl -X PATCH https://api.kaiv.ai/api/bridge/v1/servers/<server-id>/tools/<tool-id> \
  -H "Authorization: Bearer $KAIVA_TOKEN" -H "Content-Type: application/json" \
  -d '{"exposed": true}'
```

### When the API changes

Re-read the spec from the server's page, or:

```bash
npx @kaiva/cli bridge introspect <server-id>
```

New operations arrive switched off. A tool whose meaning changed is held until you publish or reject the change,
so AI clients keep the version they had. `introspect` exits with code 3 when a change is held.

```bash
npx @kaiva/cli bridge promote <server-id>   # publish the held change
npx @kaiva/cli bridge reject <server-id>    # discard it and keep what is served
```

## Kaiva Bridge Management API

The REST API behind the CLI and the console: create servers, switch tools on, publish, make keys and test-call a
tool from your own scripts or CI.

- Base URL: `https://api.kaiv.ai/api/bridge/v1`
- Full description (OpenAPI 3.1): [kaiv.ai/bridge/openapi.json](https://kaiv.ai/bridge/openapi.json)
- Errors return `{ "error": "<code>", "message": "<what to do>" }` with the HTTP status.
- Every request is scoped to the key's workspace.

### Authentication

Create a **management key** (`kv_mgmt_...`) in the console under Keys & access (admin or owner role) and send it as a
bearer token:

```bash
export KAIVA_TOKEN=kv_mgmt_...
curl https://api.kaiv.ai/api/bridge/v1/servers -H "Authorization: Bearer $KAIVA_TOKEN"
```

Management keys work only here, and gateway keys (`kv_live_...`) only on MCP addresses: the two are never
interchangeable. A management key can create gateway keys, but never another management key. The CLI reads the same
key from `KAIVA_TOKEN` (or `KAIVA_BRIDGE_TOKEN`) in place of a saved login.

### From a spec to a live MCP server

```bash
API=https://api.kaiv.ai/api/bridge/v1
H="Authorization: Bearer $KAIVA_TOKEN"

# 1. Create the server (sourceType: openapi, graphql, postgres, mysql, sqlserver or mcp)
curl -s -X POST $API/servers -H "$H" -H "Content-Type: application/json" \
  -d '{"name": "my-api", "sourceType": "openapi", "sourceUrl": "https://api.example.com/openapi.json",
       "auth": {"type": "bearer", "token": "YOUR_API_TOKEN"}}'

# 2. Read the source and register its tools (they start switched off)
curl -s -X POST $API/servers/<server-id>/introspect -H "$H"

# 3. See the tools, with their ids and inputs
curl -s $API/servers/<server-id> -H "$H"

# 4. Switch a tool on
curl -s -X PATCH $API/servers/<server-id>/tools/<tool-id> -H "$H" -H "Content-Type: application/json" \
  -d '{"exposed": true}'

# 5. Publish: the MCP address goes live with the tools that are on
curl -s -X POST $API/servers/<server-id>/publish -H "$H"

# 6. A gateway key for an AI client or your app (shown once)
curl -s -X POST $API/keys -H "$H" -H "Content-Type: application/json" \
  -d '{"label": "my-app", "serverIds": ["<server-id>"]}'

# 7. Test-call a tool
curl -s -X POST $API/servers/<server-id>/tools/<tool-id>/invoke -H "$H" -H "Content-Type: application/json" \
  -d '{"arguments": {"limit": 5}}'
```

For a spec with no public URL, send it as text: `"sourceContent": "<the spec>"` with `"apiBase": "https://api.example.com"`
instead of `sourceUrl`. For a database, `sourceUrl` is the connection string.

### Endpoints

| Method | Path | What it does |
|---|---|---|
| GET | `/servers` | List servers in the workspace |
| POST | `/servers` | Create a server: `{ name, sourceType, sourceUrl or sourceContent, apiBase?, auth? }` |
| GET | `/servers/{id}` | Server detail with its tools and input schemas |
| DELETE | `/servers/{id}` | Delete a server |
| POST | `/servers/{id}/introspect` | Read the source and register its tools |
| PATCH | `/servers/{id}/tools/{toolId}` | Switch one tool on or off: `{ exposed: true or false }` |
| POST | `/servers/{id}/publish` | Publish; the MCP address goes live |
| POST | `/servers/{id}/tools/{toolId}/invoke` | Test-call a tool: `{ arguments: {...} }` |
| GET | `/servers/{id}/revisions` | Contract history: when the tools changed |
| POST | `/servers/{id}/revisions/{revId}/promote` | Publish a held change |
| POST | `/servers/{id}/revisions/{revId}/reject` | Discard a held change and keep what is served |
| POST | `/documents/servers` | Create a documents server: `{ name }` |
| POST | `/documents/servers/{id}/documents` | Upload one file (multipart, field `file`); the same file name replaces that document |
| GET | `/documents/servers/{id}` | Its documents and how each is getting on (queued, page n of m, ready, failed) |
| GET | `/keys` | List gateway keys |
| POST | `/keys` | Create a gateway key: `{ label, serverIds: [id] }` (shown once) |
| DELETE | `/keys/{id}` | Revoke a key |
| GET | `/audit?limit=100` | Call log, newest first |
| GET | `/metrics?range=24h` | Workspace numbers for 1h, 24h, 7d or 30d |

The no-account endpoint sits outside this base and needs no key: `POST https://api.kaiv.ai/api/bridge/claimable`
(see [Try it with no account](#try-it-with-no-account)).

The CLI does all of this in one command: `npx @kaiva/cli bridge push my-api --openapi <url> --read-only`.

## Connect an AI client to a Kaiva Bridge MCP server

Every Bridge server has one address, shown on its Connect tab in the console:

```
https://api.kaiv.ai/api/bridge/mcp/<your-server>
```

It is a standard MCP server over Streamable HTTP, so Claude, ChatGPT, Cursor, VS Code, Codex, Windsurf, Cline, Zed
and any other AI client that speaks Streamable HTTP can use it. A client either signs in with your Kaiva account
(no key to copy), or sends a gateway key (`kv_live_...`) as `Authorization: Bearer <key>`.

A gateway key calls one server. Create it on the server's Connect tab, or with the CLI. Use one label per client;
`--replace` revokes the earlier key with that label:

```bash
npx @kaiva/cli bridge key <server-id> --label codex --replace
```

The key is shown once. Keep it out of git.

### Claude (claude.ai and Claude Desktop)

Open Settings → Connectors, click Add, then Add custom connector. Paste the server's address as the connector URL
and click Add, then Connect, and sign in with your Kaiva account. Leave the advanced settings (client ID and secret)
empty. A connector added on claude.ai is in Claude Desktop too.

### Claude Code

```bash
claude mcp add --transport http your-server https://api.kaiv.ai/api/bridge/mcp/your-server
# with a key instead of signing in:
claude mcp add --transport http your-server https://api.kaiv.ai/api/bridge/mcp/your-server \
  --header "Authorization: Bearer kv_live_..."
```

Or let the CLI write the project's `.mcp.json` (`--global` for every project):

```bash
npx @kaiva/cli bridge install your-server --client claude-code
```

Run `/mcp` in Claude Code, choose the server and sign in.

### ChatGPT

On the web, open chatgpt.com/plugins, click +, then Add custom MCP server. Give it a name, paste the server's
address as the Server URL, choose OAuth, tick I understand and want to continue, and click Create as a plugin.
Install it and sign in with your Kaiva account. In a chat, type @ and choose the plugin.

OpenAI lists custom MCP servers for ChatGPT Pro, Business, Enterprise and Edu. After you switch tools on or off in
Bridge, refresh the plugin from its details page in ChatGPT.

### Cursor

`~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "your-server": {
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server"
    }
  }
}
```

Then open Cursor's Settings → MCP and click Connect next to the server to sign in with your Kaiva account. With a
key instead:

```json
{
  "mcpServers": {
    "your-server": {
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server",
      "headers": { "Authorization": "Bearer kv_live_..." }
    }
  }
}
```

Or: `npx @kaiva/cli bridge install your-server --client cursor` (`--project` for this folder's file).

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`. VS Code nests servers under `servers`, not `mcpServers`:

```json
{
  "servers": {
    "your-server": {
      "type": "http",
      "url": "https://api.kaiv.ai/api/bridge/mcp/your-server"
    }
  }
}
```

Or open the Command Palette, run MCP: Add Server, choose HTTP and paste the address. VS Code opens a browser to sign
in with your Kaiva account; no key is stored in the file. With a key instead, add
`"headers": { "Authorization": "Bearer kv_live_..." }` next to `url`.

MCP in VS Code needs the GitHub Copilot extension, signed in, and agent mode in Copilot Chat. MCP: List Servers
shows whether it connected.

### Codex

`~/.codex/config.toml`:

```toml
[mcp_servers.your-server]
url = "https://api.kaiv.ai/api/bridge/mcp/your-server"
http_headers = { "Authorization" = "Bearer kv_live_..." }
```

### Any other client

Give it the address and, if it does not offer sign-in, the header `Authorization: Bearer kv_live_...`. For your own
code, see [Call an MCP server from your code](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md#call-a-kaiva-bridge-mcp-server-from-your-code).

### Check the connection

```bash
npx @kaiva/cli bridge doctor your-server
npx @kaiva/cli bridge doctor your-server --call get_orders --args '{"limit": 1}'
```

`doctor` checks the address, sign-in, that the server is live with tools switched on, the MCP handshake and the
tool list. Each step passes, fails with a code and a fix, or says it did not run. A client usually needs restarting
before it lists a new server's tools. Error codes: [Errors and fixes](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md#errors-and-fixes).

## More

- Everything Kaiva Bridge converts (APIs, databases, documents, spreadsheets and remote MCP servers), the Management API and errors: [the Kaiva Bridge docs](https://github.com/ai-kaiva/bridge/blob/main/docs/README.md), Context7 library `/ai-kaiva/bridge`
- On the website: https://kaiv.ai/bridge/docs/openapi
- A new Postgres database for your app, with an MCP server built in: Kaiva Cloud, Context7 library `/ai-kaiva/cloud`

<!-- Generated by scripts/gen-context7-libraries.mjs from packages/bridge-cli/docs/README.md in Kaiva's source. Changes go there. -->
