# Changelog

## [2.1.1] - 2026-12-21

### Changed
- When an NPC fare is above the limit of the settings, the driver gets a message with the meter and the paid amount.
- Smoother click animation: it always plays to the end, also when the window or the page changes, and pressed buttons come back softly.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `client/modules/npc.lua`
- `locales/*.json`
- `server/modules/npc.lua`
- `web/*`

## [2.1.0] - 2026-12-20

### Added
- Player tutorial in the taxi office and in the taxi menu (15 languages).

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `locales/*.json`
- `web/*`

## [2.0.2] - 2026-12-20

### Fixed
- Pages can no longer stay empty when you switch between them very fast.
- Small windows without a logo do not show the same icon twice in the header.

### Files
- `CHANGELOG.md`, `fxmanifest.lua`
- `web/*`

## [Unreleased]
- New: the map name of the office and the garage can be set on the panel (empty = the default text).

### Files
- `client/modules/garage.lua`, `client/modules/office.lua`, `client/modules/state.lua`
- `locales/*.json`
- `server/modules/settings.lua`
- `shared/defaults.lua`
- `web/*`

## [2.0.1] - 2026-12-19
- All 15 languages are now complete (before, 13 of them showed many texts in English).
- Fixed: the integrations hint showed an old text in the other languages.

### Files
- `fxmanifest.lua`
- `locales/*.json`

## [2.0.0] - 2026-12-19
- New name: `bxnde-taxi`. The old tables are renamed at the first start, all data stays.
- The company name is now a setting.
- New permissions: settings, licences and levels each have their own rule.
- New Discord logs: any number of webhooks, each with its own categories.
- New security: every request is checked by the server.
- Vehicle keys, fuel, glovebox and item data now work through bxnde-bridge.
- Fixed: the anticheat banned players when they returned a company taxi.
- Fixed: two fast clicks could take out two company taxis.
- The old webhook is moved to the new list.

### Files
- `client/custom.lua`
- `client/modules/*`
- `fxmanifest.lua`
- `locales/*.json`
- `server/custom.lua`
- `server/discord.lua` (new)
- `server/modules/*` (`webhooks.lua` removed, `logs.lua` new)
- `server/permissions.lua` (new)
- `server/security.lua` (new)
- `shared/defaults.lua`, `shared/utils.lua`
- `types/taxi.lua`
- `web/*`
