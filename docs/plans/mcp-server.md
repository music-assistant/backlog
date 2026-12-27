# Builtin MCP server: technical plan

Status: decided with the maintainer on 2026-11-04, revised on 2026-12-27. Story and epic: see the
backlog issues linked from the README.

## Summary

Music Assistant has a small, builtin Model Context Protocol (MCP) server, written against the
existing aiohttp webserver with no new dependencies. It serves `POST /mcp` on every install and
takes any Music Assistant token as bearer.

Home Assistant is the main way in. Running as add-on, the server is found through the Supervisor
discovery that ESPHome's Device Builder also uses: one card, one click, and the token comes with
the discovery. A server outside the add-on (Docker) is handed to Home Assistant by the Music
Assistant integration, which already has its address and a token. Home Assistant's own MCP server
passes the tools on, so an assistant connected to Home Assistant gets the Music Assistant tools
too, including cloud assistants that can not reach a home network address.

Assistants that run on the user's own machine (Claude Code, Cursor, VS Code, Codex, Gemini CLI)
connect directly with a Music Assistant token. A sign-in with OAuth is for servers with their own
https address only, as the MCP spec does not allow it on plain http.

The community `fastmcp_server` plugin stays available as an extended alternative, named "MCP
Server (Community)", and moves to the community catalog ([community-catalog.md](community-catalog.md),
section 9).

## Verified facts (2026-12-27)

Home Assistant `mcp` integration, the MCP client (core `dev`, `homeassistant/components/mcp/`,
`mcp==2.3.0`):

- Config flow sources: `user` (manual URL) and `hassio` (Supervisor discovery, core#180378). No
  zeroconf and no integration discovery.
- The discovery payload is `{"service": "mcp", "config": {"url": "<url>", "token": "<token>"}}`.
  The token is optional, stored on the entry, sent as bearer and updated when the app announces
  again (core#190779, core#191700; in Home Assistant 2026.12).
- The manual form asks for a URL only. A 401 diverts the flow into OAuth: protected resource
  metadata, then the authorization server metadata, then a client id and secret the user pastes
  (Application Credentials). PKCE and the resource indicator are sent (core#195129). No dynamic
  client registration; a client ID metadata document is an open draft (core#184599).
- `tools/call` carries `_meta["io.home-assistant/user_id"]` when the conversation has a user and
  the entry came from an app (`source == hassio`); a server the user typed in never gets it. Voice
  satellites have no user.
- Transport: streamable HTTP first, SSE fallback only when the first POST gets 404 or 405. It uses
  `initialize`, `tools/list` and `tools/call` with a fresh session per call, protocol version
  2025-11-25. No prompts, no resources.
- Every linked MCP server registers as an LLM API whose tools carry the server name as prefix
  (core#194542).

Home Assistant `mcp_server` integration, the MCP server (`homeassistant/components/mcp_server/`):

- It serves the LLM APIs registered in Home Assistant, all of them by default, so the tools of
  every MCP server Home Assistant is linked to as well. Calls run as the signed-in Home Assistant
  user, whose id travels on to the linked server as described above.
- It has what a home server lacks: an https address (Home Assistant Cloud or the user's own
  domain) and a sign-in of its own.

Home Assistant `music_assistant` integration:

- Finds a server through zeroconf (`_mass._tcp`) or the Supervisor. Outside the add-on the user
  signs in on the server's sign-in page and the integration stores a long-lived token of that
  account. As add-on it gets the token of the `homeassistant_system` account with the discovery.
- It passes the Home Assistant user of a call as the `user` argument of commands such as
  `play_media`; the server acts as the linked account when the token holds `users.impersonate`.

ESPHome Device Builder (`esphome/device-builder` #2733, #2736; `esphome/esphome` #19413;
`esphome/home-assistant-addon` #272):

- Hand-rolled JSON-RPC on aiohttp, no `mcp` runtime dependency. Methods: `initialize`, `ping`,
  `tools/list`, `tools/call`. GET answers 405.
- Trust: the request must arrive on the ingress site, and the TCP peer must be loopback or the
  Supervisor. No token yet (backlog#389).
- The add-on `config.yaml` must list `mcp` under `discovery:`, or the Supervisor refuses the post
  with 403.

Music Assistant server:

- One aiohttp app on two sockets (`helpers/webserver.py`). Public port 8095. Internal port 8094
  only when running as add-on. Dynamic routes serve on both.
- The token of the `homeassistant_system` account is refused anywhere but on the internal socket.
- `DiscoveryController` posts the `music_assistant` and the `mcp` discovery at startup and every
  24 hours through `helpers/hassio.supervisor_request`.
- `resolve_impersonated_user` maps a Home Assistant user to its linked account and requires
  `users.impersonate` to act as another user. The admin role and the service role hold that scope.
- The sign-in flow has PKCE, a one-time code and a consent page for an untrusted return address
  (`helpers/login_flow.py`, backlog#185).

MCP spec (revision 2026-07-28):

- No network discovery. No mDNS service type is registered for MCP and no known client browses
  for one. MCP server cards are an optional extension (a document at `<mcp url>/server-card`)
  without readers among the mainstream clients.
- The revision drops `initialize` and sessions: version and capabilities travel in `_meta` of
  every request and a server must answer `server/discover`. A server may serve both eras on one
  endpoint. Claude Code, Cursor, Codex, VS Code and Home Assistant still open with `initialize`.
- Authorization is optional. When used, the server publishes RFC 9728 protected resource metadata
  and names it in `WWW-Authenticate`. The authorization server may be a separate issuer. Its
  endpoints must use https, and a redirect address must be https or loopback. Clients register
  with a pre-registered id, else a client ID metadata document, else dynamic client registration
  (RFC 7591), which is deprecated.
- Claude Code, Cursor, VS Code, Codex and Gemini CLI run on the user's machine and take a static
  bearer token in their configuration. claude.ai and ChatGPT connect from the vendor's cloud and
  need a public https address.

## Decisions

1. Own builtin server, not the community plugin. Zero new dependencies, hand-rolled stateless
   streamable HTTP like ESPHome.
2. A builtin plugin provider `providers/mcp_server/` (`type: plugin`, `builtin: true`,
   `allow_disable: true`), display name "Model Context Protocol Server (MCP)". The Home Assistant
   discovery post stays in the `DiscoveryController`.
3. A fixed, hand-written tool set with compact results, plus the tools providers declare in their
   manifest. No prompts, no resources, no policy layer: a tool runs as the request's user and the
   existing roles, scopes and filters apply.
4. Every request needs a bearer token. As add-on, Home Assistant gets the token of the
   `homeassistant_system` account with the Supervisor discovery.
5. Outside the add-on, the Home Assistant `music_assistant` integration hands the address and its
   own token to the `mcp` integration, which shows the same confirm card as for an app
   (backlog#778). No OAuth and no https are involved.
6. A tool call runs as the Home Assistant user named in `_meta` when the token may act for another
   user (`users.impersonate`) and that user is linked to an account. This is the rule the API
   applies to its `user` argument. A user that is not linked leaves the call running as the
   account of the token; an account is never created.
7. The server does not announce itself on the network: nothing reads such an announcement, and it
   could not carry a token.
8. OAuth sign-in (backlog#383) is for a server with an https External URL. Clients identify with a
   client ID metadata document; dynamic client registration is the fallback.
9. No hosted relay for cloud assistants now. They reach Music Assistant through Home Assistant's
   MCP server, or on the server's own https address behind a reverse proxy.
10. The community plugin is named "MCP Server (Community)" with a description that says it is the
    extended server with its own options.

## Architecture

### Transport (`providers/mcp_server/transport.py`)

- Route `POST /mcp` registered with `mass.webserver.register_dynamic_route`; other methods answer
  405 with `Allow: POST`.
- `Content-Type` must be `application/json` (else 415; this forces a CORS preflight for browser
  callers). `Accept` must include `application/json` (else 406). Body is one JSON-RPC 2.0 message;
  a batch array is refused with 400.
- `MCP-Protocol-Version` header: absent means 2025-03-26; a value outside
  `{2025-03-26, 2025-06-18, 2025-11-25}` is 400.
- A notification or response gets 202 with an empty body. A request gets 200 with one JSON-RPC
  response object; JSON-RPC errors are HTTP 200. No `Mcp-Session-Id`, no SSE: the server is
  stateless.
- Methods: `initialize`, `notifications/initialized` (202), `ping`, `tools/list`, `tools/call`.
- Origin: when an `Origin` header is present it must match one of the server's own origins
  (loopback, base URL, external URL), else 403. Requests without `Origin` (server-side clients)
  pass.

### Trust and identity (`providers/mcp_server/auth.py`)

- `Authorization: Bearer <token>` through `get_authenticated_user(request)`. Missing or invalid:
  401 with `WWW-Authenticate: Bearer realm="Music Assistant"`. The OAuth sign-in adds
  `resource_metadata="..."` to that header.
- The user of a call: `tools/call` reads `params._meta["io.home-assistant/user_id"]` (a
  reverse-DNS prefix as the MCP spec asks, the key Home Assistant sends) and resolves it with
  `resolve_impersonated_user(..., HOME_ASSISTANT, ..., required=False)`, see decision 6. A linked
  account that is disabled is refused, not replaced by the account of the token. No tool ever
  takes a `user` argument.
- Each tool declares its scopes; the dispatcher checks them for the authenticated and for the
  impersonated user, and the tools check player access, so a restricted member sees and controls
  exactly what the API would allow.

### Tools (`providers/mcp_server/tools.py`, `provider_tools.py`)

A small decorator (`@mcp_tool(name, scope)`) registers an async function and derives the JSON
`inputSchema` from its signature and the `:param:` lines of its docstring. Descriptions are written
for a language model (English, not translated). Results are compact dictionaries, never raw Music
Assistant objects. Errors come back as a tool result with `isError: true` and a one-line message.

Players are addressed by id or name, media by uri or by a name that the tool resolves through
search. The builtin tools cover search, players and their queues, playback, volume, favourites,
playlists and grouping. A provider adds its own tools through its manifest; they are offered as
`<domain>__<id>` to the users that may use an instance of that provider.

### Home Assistant outside the add-on (backlog#778)

- Home Assistant core `mcp`: an integration discovery step that takes `url`, `token`, a name and a
  unique id from another integration, shows the confirm card and stores the token like the app
  discovery does. A new discovery with the same unique id updates the address and the token. The
  user of a call is sent for such an entry as for an app entry.
- Home Assistant core `music_assistant`: once connected to a server that does not run as add-on
  and has the `mcp_server` plugin loaded, it starts that discovery with its own address of the
  server plus `/mcp` and its token. A new sign-in starts it again, which updates the token.
- Server: decision 6.
- The token is the one the integration holds, so both entries stop working together when it is
  revoked.

### Sign in from an AI assistant (backlog#383)

Served on an https External URL only: `/.well-known/oauth-protected-resource/mcp`,
`/.well-known/oauth-authorization-server`, `GET /oauth/authorize` (the existing sign-in page, then
a consent page naming the client), `POST /oauth/token` (authorization code with PKCE S256, optional
refresh) and `POST /oauth/register` as fallback. Issued tokens are regular Music Assistant tokens
named after the client, so they show up and can be revoked in the existing token list. It reuses
`PendingLoginStore` and `verify_pkce`, and whatever sign-in methods the server has apply by
themselves. Fetching a client ID metadata document needs an outbound request to the client's https
address.

### Provider (`providers/mcp_server/__init__.py`, `manifest.json`, `strings.json`)

- `type: plugin`, `builtin: true`, `allow_disable: true`, `multi_instance: false`, stage
  `stable`, codeowners `@music-assistant`. No requirements and no settings.
- Enabling the plugin registers the route and, as add-on, puts the card in Home Assistant;
  disabling it removes both.
- Discovery: when loaded as add-on, the `DiscoveryController` posts
  `{"service": "mcp", "config": {"url": "http://<HOSTNAME>:8094/mcp", "token": "<token>"}}` next
  to the `music_assistant` discovery, at startup and on the daily cycle. The returned uuid is kept
  so a disable or unload sends `DELETE /discovery/<uuid>`, which removes the Home Assistant entry.
  A 403 from the Supervisor (add-on config without the `mcp` discovery) is logged once at info
  level.

## Phases

Done: the add-on change (backlog#380), the builtin plugin with its tools and discovery
(backlog#381), the token and the user in Home Assistant's `mcp` integration (backlog#382).

1. Home Assistant outside the add-on (backlog#778): the two Home Assistant core changes and the
   server change of decision 6, checked in the lab with a server in Docker.
2. Docs (backlog#384): a page on music-assistant.io for Home Assistant, for assistants through
   Home Assistant's MCP server and for direct clients with a token.
3. OAuth sign-in on an https External URL (backlog#383), after the sign-in policy work of
   backlog#186 that changes the same code.

Later, not planned now: the 2026-07-28 protocol revision next to the current one, once a client
needs it; an MCP server card once assistants read it; the same token protection for ESPHome's
Device Builder (backlog#389, with the ESPHome team); a hosted relay over the Remote Access
connection, the only way a cloud assistant could reach a server without an https address.

## Risks and open points

- The hand-over between two Home Assistant integrations needs the agreement of the Home Assistant
  team, like the token in the app discovery did.
- Outside the add-on the integration's token belongs to the account that set it up. When that is
  not an admin or service account, every call runs as that account and the user of a call is
  ignored.
- A voice satellite often has no user id in the Home Assistant context, so per-user behaviour
  through Home Assistant is partial by nature.
- A server without Home Assistant and without an https address is only reachable for assistants
  on the home network, with a token.
- The chain from a cloud assistant through Home Assistant's MCP server to Music Assistant follows
  from the code of both integrations and is to be confirmed in the lab.
