# License keys and device activations

Keys minted at purchase that shipped software validates. Docs: https://docs.yard.sh/platform/projects/license-keys.md (settings, when keys are generated, testing), https://docs.yard.sh/api/licenses/validate-license.md (request, response, every `error_code`), https://docs.yard.sh/guides/license-keys/license-key-validation.md (an activation screen end to end). Plan-gated: `.team_permissions.license_keys`; the server answers `upgrade_required`.

## Settings

- `license_key_enabled`, `activations_enabled`, `max_activations` (1-10000 per key): in `yard init --spec` or `yard projects edit --spec` (projects.md). Enabling keys on a project that already has purchases mints the missing keys and emails every holder; the command does not ask first.
- A purchase mints one key for `single`, `seat_count` keys for `fixed_pack` and one per seat for `per_seat`. Users see their keys in the Library.
- Each sandbox carries its own copy of these settings (copied at creation, then independent), set on its Sandbox Settings page, with the Update Sandbox endpoint or through MCP.

## Validating

- In JavaScript, TypeScript or Rust, use the SDK's `checkLicense` / `check_license` (api.md, SDKs), which can also keep the last answer for when the app is offline.

Validate with an API key holding `licenses:validate` (plus `licenses:activate` when the check names a device), at the address that names the team (its username or id) and the project (its slug or id), sending the key, and optionally a device and a sandbox. The project the address names keeps a key bought for another project from validating (`license_not_for_project`). An installed app keeps the address it was built with, so it builds in both ids, which never change: the team's is `.active_team_id` from `yard team --json` and the project's `.project_id` from `yard projects show <slug> --json`; names would break it on a rename. The call and its fields: https://docs.yard.sh/api/licenses/validate-license.md. Letter case and surrounding spaces in the key are ignored.

- Send `Yard-Version` with the check, built into the app like the ids (api.md, The Yard version).
- Only a `200` answers for the key: `valid: true`, or `valid: false` with an `error_code` to branch on (never match the message). `401` and `403` are about the team's API key or plan and `429` and `5xx` are transient, so shipped software keeps its last answer rather than locking the user out. `license_validation_disabled` means the team's plan no longer includes keys, not that the user's key is bad.
- Activations: only a validate that names a device counts against `max_activations`. A new device is refused once every slot is used, a known device keeps validating, and a validate without a device checks the key alone, so name it on every check. Deactivating a device frees a slot (https://docs.yard.sh/api/licenses/deactivate-device.md); users also manage devices from their Library.
- Sandbox keys are opt-in: validate and deactivate find a sandbox's keys only when the call names the sandbox. Without it, and for an unknown sandbox name, a sandbox key answers exactly like an unknown key (`license_not_found`), so a simulated purchase never unlocks a shipped build. A test build sends the sandbox's name.
- API keys are Pro-only (api.md). Installed software fetches updates with the license key itself, not an API key (updates.md).

## Testing end to end

```sh
yard sandbox create staging                       # inherits the project's license settings
yard keys create --spec - --json <<<'{"name":"local-validate","scopes":["licenses:validate","licenses:activate"]}'   # capture .key
TEAM=$(yard team --json | jq -r .active_team.username)
# Buy the project inside the sandbox from its checkout page (simulated, no card), then
# validate the key with $YARD_API_KEY at the address naming $TEAM and <slug>, the sandbox
# "staging" and a device id such as "laptop-42", as validate-license.md shows.
yard sandbox delete staging --yes                 # keys and activations go with it
```
