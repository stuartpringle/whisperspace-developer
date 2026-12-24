# Whisperspace Developer Docs

Developer documentation workspace for `https://developer.whisperspace.com`.

## Purpose

This repo now serves as the lightweight integration-reference surface for the Whisperspace ecosystem.

It is not a full docs toolchain yet. The published artifact is still [dist/index.html](/hdd/sites/whisperspace/developer/dist/index.html), maintained directly, and it should reflect the real workspace contracts and workflow.

## Canonical Sources

- Workspace root: `/hdd/sites/whisperspace`
- Ecosystem policy: `/hdd/sites/whisperspace/AGENTS.md`
- Ecosystem overview: `/hdd/sites/whisperspace/PROJECT-OVERVIEW.md`
- Security baseline: `/hdd/sites/whisperspace/PROJECT-SECURITY.md`
- Rules/character APIs: `/hdd/sites/whisperspace/rules-api`
- Shared SDK and schema: `/hdd/sites/whisperspace/sdk`

## Public Entrypoints

- Developer docs host: `https://developer.whisperspace.com`
- Rules API metadata: `https://rules-api.whisperspace.com/rules-api/latest/meta.json`
- Rules bundle: `https://rules-api.whisperspace.com/rules-api/latest/rules.json`
- Calc schema index: `https://rules-api.whisperspace.com/rules-api/calc/schemas/index.json`
- Character schema endpoint: `https://rules-api.whisperspace.com/character-api/schema.json`
- Builder app: `https://builder.whisperspace.com`
- OBR extension manifest (sheets, GM tools and rules in one extension): `https://obr.whisperspace.com/manifest.json` (the old GM manifest at gm.whisperspace.com only serves a "moved" notice)
- Foundry system manifest: `https://foundry.whisperspace.com/system.json`

## Shared Contract Notes

- Character record source of truth is `CharacterRecordV1` in `/hdd/sites/whisperspace/sdk/schema/character-record.v1.json`.
- Browser auth for `character-api` is cookie + CSRF based.
- Shared client transport lives in `@whisperspace/sdk/platform-client`.
- Rules/calc/character consumers should prefer the shared SDK client over repo-local transport helpers.
- The workspace command surface lives at `/hdd/sites/whisperspace`, not inside `rules-api`.

## Root Workflow

Run these from `/hdd/sites/whisperspace`:

```bash
npm run codex:audit:status
npm run compat:check
npm run sdk:readiness
npm run platform:readiness
npm run observability:check
npm run ecosystem:release
```

## Consumer Map

- `character-builder`
  - canonical authoring UI
  - consumes shared platform client for auth, character CRUD, admin flows, rules assets, and calc calls
- `docs`
  - public rules reader
  - consumes rules metadata and rules JSON through the shared platform client with local cache orchestration
- `obr/sheet`
  - the Owlbear Rodeo extension: character sheets, GM tools and rules in one
  - the GM extension that used to be `obr/gm` is part of it
- `foundry`
  - the Foundry VTT system (install link: `https://foundry.whisperspace.com/system.json`)
- `core`, `sheet-ui`
  - shared by both virtual tabletops: rules and combat logic, and the sheet and GM panels; neither imports a VTT's own SDK

## Update Discipline

Keep this repo focused on:
- public entrypoints and environment expectations
- shared contract references and auth expectations
- root workflow and release/audit commands
- repo-role summaries for active consumers
- integration pitfalls that are useful to engineers across repos

## The public page

`dist/index.html` (the live docroot: edit a copy, back up `dist/`, then copy it in) is written for outside developers: public rules data, calc endpoints, schemas, integration tokens and the Owlbear manifest. Keep internal paths, repo names, workspace commands and admin-only features off it. It uses the shared Whisperspace header and theme (shared-ui, `?v=` = shared-ui's version) with the account button; "Developers" in the sites row is a `preview` menu item, shown only here. The internal reference that used to be on it lives in this README.

If a real docs stack is added later, document the actual build command here and keep the published artifact current with it.
