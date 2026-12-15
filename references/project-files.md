# Project files: settings.json, push, pull, status

The working directory contract and how it syncs with a release. Docs: https://docs.yard.sh/v1/platform/getting-started/yard-cli/commands.md (sections "Project files" and "When the release changed too"), https://docs.yard.sh/v1/guides/landing-pages/publishing-with-an-ai-agent.md (the whole loop, with push's `--json`).

## Layout

```
<project>/
├── .yard/
│   ├── settings.json
│   ├── migrations/0001_init.sql   # default migrations.dir (database.md)
│   ├── products/gems.png          # default product icon path (products.md)
│   └── landing-page/index.html    # the landing page, a service at "/" (landing-pages.md)
└── api/_service.ts                # one directory per service: entry, _server/, static files (services.md)
```

`.yard/settings.json` (`"version": 10`). Every block is optional to read, but the files `yard init` and the server write list them all (except `auth`, below, and `downloads.access`, which `yard init` leaves out), empty or at their defaults, so a new file shows every field:

```json
{
  "version": 10,
  "project_slug": "my-project",
  "ignore_files": ["*.bak", "drafts/**"],
  "services": [
    { "dir": ".yard/landing-page", "name": "landing-page", "url": "/", "access": "public", "database_access": false, "rooms": [] },
    { "dir": "api", "name": "api", "url": "/api", "access": "authenticated", "database_access": true, "rooms": [] }
  ],
  "migrations": { "dir": ".yard/migrations" },
  "pricing": { "tiers": [{ "key": "base", "name": "Base", "price_cents": 1900, "is_default": true, "pricing_model": "one_time" }] },
  "products": [{ "key": "gems", "name": "500 Gems", "type": "consumable", "price_cents": 499, "requires": ["base"], "icon": ".yard/products/gems.png" }],
  "downloads": {
    "buttons": [{ "condition": "ends_with", "value": ".dmg", "label": "Download for Mac" }],
    "access": [
      { "condition": "has_extension", "value": "dmg", "tiers": ["base"], "products": [] },
      { "condition": "starts_with", "value": "beta-", "signed_in": true }
    ]
  }
}
```

- `project_slug`: the project this directory belongs to (a pull keeps yours). `ignore_files`: globs (`**` matches any depth) relative to each service's directory and the migrations directory; dotfiles are always ignored.
- `services[]`: services.md; the entry with `"url": "/"` is the landing page (landing-pages.md). `migrations.dir`: database.md; the release records it, so changing it (here, or in the dashboard's settings.json) moves the release's migrations, and `yard pull` moves the local folder. `downloads.buttons` and `downloads.access`: releases.md.
- `auth.sign_in_path` (`"auth": { "sign_in_path": "/login" }`): the project's own sign-in page for project accounts (yard-auth.md). Set only in this file: no block means none, and written files carry the block only when a path is set. Rules: starts with `/`, at most 256 characters, letters, digits and `. _ ~ -` between single slashes, no `.` or `..` segment, and a first segment that is not `__yard` and does not start with `@`; a push that breaks one is refused with the reason. The page must also fall under a `public` service: a push, a dashboard save or a GitHub sync of a file that puts it under a service that needs sign-in is refused with `sign_in_page_not_public` and the reason, and so is publishing such a release, whether project accounts are on or not (yard-auth.md). A public service at the page's path with no files yet is accepted. It travels with the release, needs no plan, and does nothing while project accounts are off.
- `auth.authorize_path` and `auth.device_path` (`"auth": { "sign_in_path": "/login", "authorize_path": "/authorize", "device_path": "/device" }`): the team's own pages that let a desktop or phone client in, after a click on Continue, and confirm the code a device with no browser shows (yard-auth.md, Clients). Each is optional, but a client of that type can't sign anyone in without its page while project accounts are on, and the Authentication page warns beside it under Clients. The same path rules as `auth.sign_in_path`; each page may be in any service a signed-in visitor can open, gets `embed.js` while project accounts are on, and is framed only by its own origin. Set only in this file and travels with the release; nothing checks that the path is a real page, so name one that exists. They name pages on yard only: the team's own site names its pages in the dashboard (yard-auth.md, Sign-in on the team's own site). `auth.app_sign_in_path` is gone: a push, a dashboard save or a GitHub sync that names it is refused with "auth.app_sign_in_path is now auth.device_path", and so is a release's stored settings.json that still has it when yard reads it again (making a draft from it, say); `yard dev`, `yard service check` and every CLI command that reads the file stop with the same message: change the key and push again.
- `auth.helper_paths` (`"auth": { "sign_in_path": "/login", "helper_paths": ["/account/security", "/app/*"] }`): more of the team's own pages that get yard's helper script while project accounts are on, such as the settings page where a project account sets up an authenticator app or passkeys (yard-auth.md, Second step); without it such a page has no `window.yard`. At most 10, none twice; each a path held to `auth.sign_in_path`'s rules (matched with or without one trailing slash), or one ending in `/*` for a page and every page under it by whole segments (`/app/*` covers `/app` and `/app/x`, never `/apple`), and `/*` alone covers every page. A page in a service that needs sign-in gets `window.yard.project` as `null` (the helpers work without it), and the service that holds a helper page is framed only by its own origin while project accounts are on (with `/*`, every service). Set only in this file and travels with the release; a push, a dashboard save or a GitHub sync of a list that breaks a rule is refused with the reason, and `yard service check` and `yard dev` fail with the same reason.
- `pricing.tiers`, `products`, `downloads.buttons`: when present, a push or GitHub sync makes the release match the list exactly (`[]` removes everything); absent means managed elsewhere (dashboard, `yard projects tiers|products`). New files write these blocks empty, so delete a block from a committed file to keep managing that section elsewhere. Give every tier and product a `key` (pricing.md, products.md).
- `downloads.access` stands on its own inside the `downloads` block: present, a push or GitHub sync replaces the release's access rules with it, and `"access": []` removes them all, which makes every file public; absent, the release keeps its rules whatever the rest of the block says. So an older file, or one `yard init` wrote, never opens files up. `buttons` does not work this way: a `downloads` block without `buttons` removes the buttons. A release's stored settings.json written before access rules has no `access` until Yard next rewrites it (a dashboard edit, for example), so `yard pull` may bring one down without it, which still means "keep". Each tier and product a rule names must be in the same release (and the product not consumable), or the push is refused naming the rule; removing a tier or product a rule names is refused until the rule changes, so change both in the same file.
- The file is parsed non-strictly by the CLI and the server: a misspelled or unknown key, a tier field included, is silently dropped (every `--spec` rejects unknown fields). Re-read the file after editing it.
- A push sends settings.json first, in the same change as the other bundles; one the server refuses (`400` naming the field) lands nothing. The server rewrites each release's copy on dashboard edits, so `yard status` can show a config diff you did not make; `yard pull` merges it by top-level key.
- A file older than version 10 is rejected by every `yard` command and by the server, naming the edit: declare the landing page as the services entry `{"name": "landing-page", "dir": ..., "url": "/"}` (`dir` is what its `landing_page` block named, `.yard/landing-page` without one), delete the block, set `"version": 10`. A `landing_page` block is rejected in any file. Retired layouts (a top-level `service` block, per-directory settings files, a `database` key, `objects`, a room `class`) are rejected with an error naming the edit: make it and retry.

## Sync commands

All take `--project`, `--dir`, `--release <tag|id>` and `--json`. Writes go to your open draft or a new draft seeded from the newest published release (`--release` on a published release edits it live). The directory records its last pull or push in `.yard/sync/` (git-ignored), so push and pull are three-way: a file changed only here is pushed, one changed only in the release is left for `pull` (`release_changed`), one changed on both sides stops the command before anything moves (`conflicts`, exit 1); `yard pull --force` takes the release's copies of those files, `yard push --force` replaces them with yours. settings.json merges by top-level key, so only a key changed on both sides conflicts.

- `yard status`: what a push would do, per bundle: `to_upload`, `unchanged`, `remote_only` (the next push removes these unless `--keep`), `release_changed`, `conflicts`; `services_to_remove` lists services the settings.json it sends no longer names; `product_icons.missing` fails a push. `synced: false` (a fresh clone): a push sends every differing file and a pull refuses any differing file except settings.json. It also lists who serves the release and each deploy status.
- `yard push [--keep] [--yes] [--verbose]`: uploads changed files (each service, the landing page among them, migrations, settings.json, product icons) and removes release files missing locally; the `services` list in settings.json is the whole set, so a service taken off it is removed with all its files (`--keep` keeps files, not services; an empty list removes nothing); it asks before removing (`--yes` or `--json` skips; without a terminal it refuses unless `--yes`). Every bundle is validated before anything uploads. It prints a `Review:` URL; nothing serves a draft, so going live is `yard releases publish` (releases.md). The files land as one change (one per 64 MiB of files), so a release that is served deploys once with every file in place; a refused file, named in the error, stops the push with nothing of its change landed. Product icons go after the rest. `--json`: per bundle `{ dir, uploaded, skipped, deleted, remote_only, release_changed }`, `removed_services`, `review_url`, `errors`; exit 2 when part of the push landed before a refusal. A push with nothing to send opens no draft. Over the plan's open-draft cap: `403 draft_limit_reached`.
- `yard pull [--force | --discard]`: downloads the release (settings.json, services, migrations, icons; a service directory the release holds is created). Default: the open draft, else the newest published release; an error when neither exists. `--discard` makes every file match the release. `--json`: per bundle `{ destination, written, skipped, removed, local_changed }`.
- `yard ls`: a release's files by bundle plus its downloads, with sizes and hashes. `yard init --page`: adds the landing page service to a linked project and pushes it (landing-pages.md).

Bundle counts and sizes come from the plan: `team_permissions` `service_max_*` and `migrations_max_*` in `yard me --json`. File-type rules are in each bundle's reference file. Everything is checked before any upload.
