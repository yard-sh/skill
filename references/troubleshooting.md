# Troubleshooting index

Symptom, what it means, and where the detail is. Branch on `error_code` when there is one; the CLI's own message usually names the fix. Install and sign-in problems: https://docs.yard.sh/v1/platform/getting-started/yard-cli.md.

| Symptom | Meaning and fix |
| --- | --- |
| `426 cli_outdated` on every command | The CLI version does not match the server: `yard update` (cli.md) |
| `401 unauthorized`, "sign in again" | The 90-day session ended, was revoked, or was evicted by an eleventh sign-in: `yard login` (cli.md) |
| `403 no_team`, "A team is required" | The account belongs to no team. Not a plan problem: https://yard.sh/finish, then `yard team` (cli.md) |
| Projects or coupons missing, or under the wrong username | The CLI acts as one team, stored on the account and shared with the dashboard: `yard team`, `yard team use <username>` (cli.md) |
| `403 forbidden` | The member's team role does not allow it; upgrading does not help. `403 not_team_owner`: payouts and billing are owner-only |
| `upgrade_required` | The plan lacks the feature (license keys, activations, API keys, services and so landing pages, Yard Auth, rooms, coupons): send a spec the plan supports or point to https://yard.sh/pricing. Tier and product plan refusals are plain `400`s naming the rule (pricing.md, products.md) |
| `project_limit_reached`, `draft_limit_reached`, `channel_limit_reached`, `sandbox_limit_reached`, `api_key_limit_reached`, `domain_limit_reached`, `webhook_limit_reached`, `413 storage_limit_reached` | A plan limit; `yard me --json` `.team_permissions` has the numbers |
| `412 stale_base`, `428 base_required` | A release write without, or with a moved, base: read again and redo (api.md, SKILL.md MCP rules) |
| `yard init` refuses: "no --spec or --project given" | Bare `init` is the interactive wizard; use `--spec -` or `--project <slug>` (projects.md). A hanging `init` has a terminal attached: interrupt it |
| "<repo> is linked to <project>" | A repository syncs to one project at a time: `yard init --project <slug>` for that project, or `yard github link --move` (releases.md) |
| GitHub App not installed | `yard init --json` or `yard github link` print a single-use install link (15 min): hand it to the user and rerun (releases.md) |
| `no tier with the key "Pro"`, `the tier "pro" has been published, so its key is fixed`, `requires "Pro", which is not a valid tier key`, `tier_required_by_product` | Tiers and products are addressed by key, never by name; a published key never changes; drop a product's `requires` before removing its tier (pricing.md, products.md) |
| `product icons declared in ... not found locally`, an icon refused | Fix the `icon` path or `yard pull`; icons are exactly 256x256 PNG, JPEG or WebP, at most 1 MiB (products.md) |
| Push stops with `conflicts` | A file changed here and in the release: `yard pull --force` or `yard push --force` for those files only (project-files.md) |
| settings.json "uses the retired ... key" | An old layout (`service` block, `database`, `objects`, room `class`): make the named edit, set `"version": 10`, retry (project-files.md). A GitHub tag with an old layout fails to sync until the next tag |
| A pushed file is refused by name or extension | Service bundles, the landing page's included, have an extension allowlist and path grammar (services.md) |
| `the server code didn't build`, a deploy failed naming a file and line | Fix that file: imports are relative paths between `_service.ts`/`_service.js` and `_server/`, never a public file or a package (bundle a package into `_server/`); `yard service check` lists every problem (services.md) |
| `a service runs one entry` | Keep either `_service.ts` or `_service.js`, not both; files under `_server/` also need one of them (services.md) |
| `port 9875 is in use`, "another 'yard dev' is already running" | `--port <n>`, or stop the other session (one per working copy) (local-dev.md) |
| `yard dev`: the runtime download did not verify, or fails to start | Rerun; delete `~/.yard/runtime/` if it persists. Linux needs glibc 2.35+, macOS 13.5+; otherwise test in a sandbox with the pin-first recipe (sandboxes.md) |
| `yard dev --json` exits with no event | A fatal refusal prints `Error: ...` on stderr; read it (local-dev.md) |
| A room still runs the old code after publishing | Rooms move to new code seconds to minutes after the service; connections end and clients reconnect; add fallbacks for new message fields (rooms.md) |
| `license_not_found` for a key bought in a sandbox | Validate and deactivate find sandbox keys only when the body names the sandbox (license-keys.md) |
| `410 payouts_missing` at checkout | Selling needs payout setup by the team owner; launching does not (checkout.md) |
| `401 sign_in_required` / `403 purchase_required` / `403 team_only` from a service `fetch` | The edge gated it: send the browser to `__yard/auth/login?return=<path>`; `team_only` means the account is not on the owning team (yard-auth.md) |
| `link_invalid`, `sign_in_page_missing`, `rate_limited`, `sign_in_unavailable` or `project_accounts_off` on a sign-in page | The project accounts sign-in calls refused: a used, expired or replaced link (ask for a new one), a release with no `auth.sign_in_path`, a limit (wait), sending not ready or paused, or project accounts off. Each refusal and what the page shows: https://docs.yard.sh/v1/platform/services/sign-in-page.md (yard-auth.md) |
| `code_invalid` from `email/verify` or `app/code` (the mail's code), or from `app` (the app's own code typed on the site) | One answer for every failure: a wrong, expired or used code, one out of its five tries, an earlier mail's, one typed in another browser than the one that asked, or a mail that carried no code. Never try to tell them apart: show "That code didn't work" and offer a new mail (yard-auth.md) |
| `request_invalid` from Continue in the app (`appContinue()` or a post to `app`) | The ask is unknown, older than 15 minutes, or already continued: the person starts again from the app (yard-auth.md) |
| Continue in the app shows a plain refusal page, or a project has no Continue page | The return link the app sent is not listed (or none is), or the ask broke a rule (`S256` challenge, scopes). The user lists the link in the dashboard only: Authentication page, App Sign-In, Return Links. `yard dev` accepts any link of the allowed kinds, so it can work locally and fail hosted (yard-auth.md, local-dev.md) |
| `yard dev` prints "App sign-in refused: the browser is signed in as a persona from the picker, which has no address." | An app is signed in as an address, and picker personas have none. Sign the browser in with the printed sign-in link or its code, then continue or type the app's code again; on a team's own page this shows as `request_invalid` or `code_invalid` (local-dev.md) |
| A sign-in mail has no code | The team's own sign-in email doesn't name `{{code}}` (add it in the dashboard's editor), or it is yard's own mail to a yard account (a teammate, someone who still signs in with yard), which never carries one: test with another address (yard-auth.md) |
| A sign-in page that shows an error, or nothing, after the link, the code or Sign in with yard, for some accounts only | Those accounts have an authenticator app or a passkey, and the page ignores the second step the answer asks for: handle it as the whole page in the sign-in page docs does, before the user turns a switch on (yard-auth.md, Second step) |
| `code_invalid` from the second step | One answer for a wrong, used or late code, or a step that ran out (10 minutes or five codes): say the code didn't work and offer to start again (yard-auth.md) |
| `too_many_attempts`, with `retry_after` | Wrong codes in a row made the account wait, up to 15 minutes; even a right code is refused until then. Show the wait (yard-auth.md) |
| `sign_in_again` from a settings page | A change to a second step needs a sign-in in the last 15 minutes: send the person to the sign-in page with a `return` back (yard-auth.md) |
| `not_a_project_account`, or `signed_out`, from a settings page | Only a signed-in project account has a second step; a yard account's user (the team included) and, in `yard dev`, a picker persona are refused (yard-auth.md, local-dev.md) |
| `passkeys_unavailable`, or a passkey button that never shows | Passkeys work only on the project's custom domain, at the project itself: not on the `yard.sh` address or in a sandbox; `passkey.supported()` says where they do (yard-auth.md) |
| `authenticator_off` / `passkeys_off` | The method's switch is off; the user turns it on in the dashboard only (yard-auth.md) |
| `no_second_step`, `passkey_limit`, `authenticator_on` | New recovery codes need a second step first; an account holds at most 10 passkeys; an authenticator app is already on, so remove it before setting up another (yard-auth.md) |
| `window.yard` is undefined on a settings page | The page isn't named in `auth.helper_paths`, or project accounts are off (project-files.md) |
| An app hosted elsewhere gets `access_denied`, or `invalid_grant` at the token exchange, for some users | Those users owe a second step, which only the project's own address can ask for; signing them in there is not supported (yard-auth.md) |
| `sign_in_page_not_public` (`400` on a push or save of settings.json, `409` on a publish), a GitHub sync failing with "The sign-in page ... is under the service ..." | `auth.sign_in_path` falls under a service that needs sign-in: make that service `public`, or add a small public service at the page's path that holds the page (yard-auth.md) |
| `503 products_unavailable` / `fulfillment_unavailable` | Yard could not look it up right now: retry, do not treat as holding nothing (products.md) |
