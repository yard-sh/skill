# REST API

For shipped software and automation: validating licenses, serving updates, managing a user's existing subscription (named by their project user id, never by email), reading and fulfilling products, sending a project's custom notifications from the team's server, Yard Auth in apps outside yard, publishing from CI. An agent managing the team's own catalog uses Yard's MCP server or the CLI instead; never create a project over HTTP.

## Where the reference lives

The endpoint reference is online and generated from the API, so this file names no endpoint shapes. Read an endpoint's page before calling it; never call one from memory.

- Index: https://docs.yard.sh/llms.txt lists every docs page with a one-line description (its header also names the docs search endpoint); each REST entry names the method, path and the credential it takes.
- Any page as Markdown: append `.md` to its URL (`https://docs.yard.sh/v1/api/licenses/validate-license.md`), or request it with `Accept: text/markdown`. An endpoint page gives the request table, JSON examples, response fields and errors, and is checked against the API on every build.
- Exact shapes: https://api.yard.sh/openapi.json (OpenAPI 3.1, about 550 KB: read `.paths | keys` or one path with `jq`).
- Start here: https://docs.yard.sh/v1/api/getting-started/introduction.md, https://docs.yard.sh/v1/api/getting-started/authentication.md (scope catalog), https://docs.yard.sh/v1/api/getting-started/error-handling.md, https://docs.yard.sh/v1/api/getting-started/conditional-writes.md.

## Addressing

Base `https://api.yard.sh`. Integration endpoints name a project by the owning **team's** username (`yard team --json` `.active_team.username`), which routinely differs from the signed-in user's, and the project's slug. Management endpoints name it by its UUID (`yard projects show <slug> --json | jq -r .id`). Each endpoint's address is on its docs page.

## Credentials

- **API key** (`Authorization: Bearer yard_...`): a team credential, Pro only (a Basic team's keys answer `403 upgrade_required`). `yard keys create [name] --scopes <csv> [--expires-in-days 7|30|60|90|365] --json` prints the secret once (`.key`); without `--scopes` it prints the scope catalog; `yard keys list` shows prefixes only. Keys survive their creator leaving; up to 100 per team. A key reaches exactly the endpoints its scopes allow (`403 insufficient_scope` otherwise; endpoints outside the reference answer `401`), and scopes do not imply one another. Integration scopes (`metadata:read`, `licenses:validate`, `licenses:activate`) are safe to ship inside an app (every install shares the key and its rate limit, so validate once at launch and keep the answer). Management scopes (`projects:*`, `releases:*`, `sandboxes:*`, `services:*`, `secrets:write`, `db:query`, `users:read`, `users:write`, `subscriptions:*`, `transactions:*`, `coupons:*`, `products:read`, `products:fulfill`, `products:grant`, `notifications:send`) act on the team's account and users: keep such keys on servers the team controls; `releases:read` downloads every file in a public channel without a purchase, so a shipped app updates with the user's license key instead (updates.md). No key can manage API keys, the team, its plan, payouts, custom domains, project media, the webhook secret or the GitHub App install: those are session-only.
- **License key** (`Authorization: Bearer <license key>` or `?license_key=`): the user's own credential for the update endpoints (updates.md).
- **Yard Auth access token**: one user of one project, from a client's OpenID Connect sign-in at the project's own sign-in address; reaches the three Yard Auth endpoints and the project's own services (yard-auth.md, Clients).

## The `sandbox` parameter

An omitted or empty `sandbox` means the project itself, the only place money is real; naming a sandbox selects it (query string on reads and subscription writes, request body on license validation; each page says). A private sandbox answers only the owning team and gives everyone else the same `404` as an unknown name. Shipped software never sends `sandbox`: license validate and deactivate find a sandbox's keys only when the body names it, and an unknown sandbox there answers like an unknown key (`200`, `valid: false`, `license_not_found`), so nothing leaks.

## Custom notifications

A project's custom notifications are emails of its own that a server sends to one of its users, named by the project user id, with a key holding `notifications:send` (Pro); there is no dashboard, CLI or MCP send. Set one up on the project's (or a sandbox's) Notifications page, with `yard notifications create` or with `save_notification` (cli.md): a fixed key set at creation, a name, declared variables (every one required in the HTML and the plain text, and given a value by every send; `project_name` and `host` are yard's), an Enabled switch, and a body the project's base template wraps, checked for well-formed, email-safe HTML on save. It goes only to the user's confirmed address (a project account nobody has signed in to, such as one Create User made, has none: `409 no_address`; invite them first). Variables are checked at send time too: a link as filled in can't be a `javascript:`, `vbscript:` or `data:` address, however the values split it (an `img` `src` may be `data:image/`), and the filled email is at most 1 MB (`400 invalid_variables`). A send answers `202` with an id once checked, and yard's queue delivers it with retries, from the project's domain and sender; History on the Notifications page shows how it went. It takes the team's per-second email turn on the spot (`429 rate_limited`, nothing queued), carries no unsubscribe link (transactional mail only), and needs the sign-in domain ready to send; one already queued when the domain stops being ready or sending pauses waits, and fails after 24 hours. A sandbox has only the notifications it copied when it was made and those added on its own page, and its subjects start with `[<name>] `. Queued messages are kept 30 days. Docs: https://docs.yard.sh/v1/platform/notifications/sending.md (variables, sandboxes, retries, every error code), https://docs.yard.sh/v1/platform/notifications/emails.md (setting one up, what yard checks), https://docs.yard.sh/v1/api/users/send-notification.md.

## Release writes need a base

Every write to a release's contents says what it was based on: `If-Match: "<version>"` (a file's `content_hash`, a product icon's `sha256`, or the matching entry of the release's `versions`), or `If-None-Match: *` to create a file that must not exist. A write answers its new version in `ETag`. A moved base is `412 stale_base` (read again and redo the change); no base is `428 base_required`. Creating, publishing, promoting and archiving a release take no base.

## Errors

Every error carries `error`, `error_code` and `error_id` (the edge's own refusals on a project's pages carry no `error_id`). Branch on `error_code`, never on the text. Common: `unauthorized` (401), `insufficient_scope` (403), `upgrade_required` and the `*_limit_reached` codes (the team's plan), `subscription_inactive` (402: the team's own Yard plan lapsed, so its keys stop working), `stale_base` (412), `base_required` (428), `rate_limited` (429). License validation answers `200` with `valid: false` and its own codes (license-keys.md); the update endpoints use 400/403/404 (updates.md). The full conventions and the `*_limit_reached` list are on the Error Handling page.
