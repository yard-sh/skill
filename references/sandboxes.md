# Sandboxes

A sandbox is an optional private copy of the project at `https://<team>.yard.sh/<slug>/@<name>/`, and on any domains added for it: its own page, services, database, secrets, rooms, simulated commerce, users and sign-in, serving its channel's current release. Docs: https://docs.yard.sh/v1/platform/sandboxes/overview.md. A project starts with none; `max_sandboxes` caps them (Basic 1, Pro 10; `403 sandbox_limit_reached`). Code never goes to a sandbox: it goes to a release in a channel, and the sandbox follows the channel.

## What serves where

The project and every sandbox always follow exactly one channel and serve its current release; nothing else picks what they serve, so to try one release in a sandbox, give the sandbox a channel of its own. A channel stores one current release at a time:

| Changes the current release | Current release after |
| --- | --- |
| publishing there, or a GitHub sync | the new release, when it is newer by publish date and the channel is not pinned; otherwise it waits in the channel |
| `releases promote <tag> [--channel <channel>]` | that release, an older one included, until a newer one is published there or another is promoted; refused (`409`) while the channel is pinned |
| the current release leaving (moved, promoted into another channel, archived, deleted) | the channel's newest remaining release |
| `channels pin <channel>` | unchanged, and held: new releases wait, and the pinned release can't leave |
| `channels unpin <channel>` | unchanged: it only removes the pin |

Moving a release into a channel (`releases move`, unarchive) never changes its current release, unless it had none: publish there, or `releases promote` it. A change moves every follower of the channel at once, the project too when it follows it (releases.md). A new sandbox follows Production, so it serves what users get until `sandbox channel <name> --sandbox <sandbox>`. Deploy status after a change: `queued` (a redeploy starts shortly), `deploying`, `failed` (the previous version keeps serving; the error is in the bundle, so fix it and push), or up to date.

Try a release before users see it, then ship it. This is the one recipe; it needs a second channel, so Pro (Basic has Production only):

```sh
yard channels create Preview                            # once
yard sandbox create preview                             # once; it starts on Production
yard sandbox channel Preview --sandbox preview          # once; preview follows Preview
yard releases publish v1.4.0 --channel Preview          # only preview serves it: browse .../<slug>/@preview/, yard service logs --sandbox preview
yard releases promote v1.4.0 --channel Production       # ships v1.4.0: it moves into Production and becomes its current release
```

Shipping moves the release out of Preview (a release is in one channel at a time), so preview falls back to Preview's newest remaining release, or nothing; data and secrets never move. A bad release already live: `yard releases promote <older> --channel Production` makes the older one current until a newer release is published there or another is promoted (releases.md).

## Visibility and commerce

- Private (the default) admits only members of the owning team, any role, by the team access signing in gives their browser, which survives signing out on the project and ends within a minute of signing out at yard.sh (yard-auth.md); everyone else signed in is sent to a Team only page on yard.sh. `yard sandbox visibility public --sandbox <name>` opens it to anyone with the URL, but only while the project itself is public and past draft, and never while it follows the project's own channel: anyone could make a free simulated purchase there, and its keys would download what the project sells. So making a sandbox public on the project's channel, moving a public sandbox onto it, moving the project onto a public sandbox's channel, and a channel delete that would put them together are each refused (`409`); give the sandbox another channel first. Visibility holds on its domains too. Without `--sandbox`, `visibility private` hides the project itself from strangers (the launch stage is separate, projects.md).
- Commerce is simulated: checkouts, trials, subscriptions (renewing on schedule), license keys, coupon redemptions and gifts all happen, no card is charged, no money moves, and amounts are computed as a real sale's would be. The team's books (`yard users`, `yard transactions`, earnings, payouts) never include it; a sandbox's commerce is on that sandbox's dashboard pages. Payout setup is not required.
- Notifications: a sandbox sends everything the project sends, email, in-app and push, to its users and to the team, so the team can test what users will get. Every email's subject and every in-app and push title starts with `[<name>] `; emails about a charge or refund say "Test purchase in the <name> sandbox. Nothing was charged."; their links go to the project's Library page at yard.sh with the sandbox named, which shows that sandbox's purchases. With the sandbox's Project Accounts switch on, yard's emails to its users are the sandbox's own (yard-auth.md); off, they come from yard's address. Email to people with no yard account (project accounts, gift recipients) is capped at 20 an hour per sandbox, and the rest that hour is dropped. Docs: https://docs.yard.sh/v1/platform/sandboxes/overview.md, section Notifications.
- A sandbox's license keys validate only when the request names the sandbox (license-keys.md). Consumables bought there are fulfilled there and refunded after 3 days unfulfilled, like real ones.
- `yard sandbox delete <name> [--yes]` removes its files, database, secrets, rooms, users, sign-in settings, clients, custom domains and all of its commerce at once. Releases belong to the project and survive.

## Sign-in

A sandbox is a full copy of the project's sign-in, so test sign-in there exactly as it runs in production, with users that never mix with the real ones. Docs: https://docs.yard.sh/v1/platform/authentication/sandboxes-and-testing.md, section Sandboxes.

- Its own users: each user is the project's or one sandbox's, with an id of its own there, so the same person in the project and in a sandbox is two users. `yard users list --project <slug> --sandbox <name>` and `yard users show` with `--sandbox` read a sandbox's.
- Its own settings, on its own Authentication page in the dashboard: the Project Accounts switch, the second-step switches, Google's switch, the sign-in limits, the bot check, Sign in required for purchases, its sign-in pages and its clients (also `yard clients --sandbox <name>`), with a sign-in address of its own that a rename never changes. Its own notifications, on its own Notifications page: the sender, the base template, the System emails and the custom notifications. A new sandbox starts from a copy of the project's settings and notifications, with project accounts off, its sign-in pages on yard and no clients; nothing is copied later, so a custom notification added to the project afterwards must be added on the sandbox's page too before it can be sent there.
- Its own domains: add one for the sandbox when the user asks (domains.md: `change_domain` `add` with `sandbox`, or `yard domains add <host> --sandbox <name>`), or the user does on the Domains page, picking the sandbox under the project. Project accounts in a sandbox need one Active at `/`, its sign-in domain, where its sign-in page, passkeys and Google work; its `yard.sh` address and its other domains send visitors there. Mail goes from that domain once it can send, and from the project's until then.
- Shared with the project: the limits on sign-in mail, and the one Google client (each has its own switch).
- `yard sandbox list` says whether each one's Project Accounts switch is on (`ACCOUNTS`, `project_accounts_enabled` in `--json`); project accounts are on only while the switch is on and the team's plan includes them (`.team_permissions.project_accounts`). Nothing but the dashboard turns the switch on: tell the user where it is (yard-auth.md).

## Commands

`visibility` and `channel <channel>` act on the project itself unless `--sandbox <name>`; `create <name>` (2-60 letters, digits and hyphens, starting with a letter), `rename <name> <new-name>` (its `yard.sh` URLs change; its users, domains and sign-in address stay) and `delete <name>` name the sandbox. All take `--project`, `--dir` and `--json`. Choosing a channel's current release is `yard releases promote`, and pinning it `yard channels` (releases.md).

`yard sandbox list --json`: `{ project: {...}, sandboxes: [...] }`, each with `slug`, `visibility`, `channel`, `channel_pinned`, `serving_release`, `releases`, `deploy_status` (`up_to_date`, `queued`, `deploying`, `failed`; after `up_to_date` a service added, removed or moved can take about a minute more to answer that way at its URL everywhere), `deploy_error`, `page_url`, `services[] { name, url }` and `project_accounts_enabled`.
