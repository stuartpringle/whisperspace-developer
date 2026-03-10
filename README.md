# Whisperspace Developer Docs

Developer documentation workspace for `https://developer.whisperspace.com`.

## Current State

This repo is currently a static placeholder, not a full docs toolchain. The published artifact is [dist/index.html](/hdd/sites/whisperspace/developer/dist/index.html), which is maintained directly for now.

There is no `package.json` or generated docs pipeline in this repo yet. Until a real docs stack is introduced, changes here are documentation/content edits plus direct placeholder-page updates in `dist/`.

## Canonical Sources

- Workspace root: `/hdd/sites/whisperspace`
- Ecosystem policy: `/hdd/sites/whisperspace/AGENTS.md`
- Ecosystem overview: `/hdd/sites/whisperspace/PROJECT-OVERVIEW.md`
- Security baseline: `/hdd/sites/whisperspace/PROJECT-SECURITY.md`
- Rules/character APIs: `/hdd/sites/whisperspace/rules-api`
- Shared SDK and schema: `/hdd/sites/whisperspace/sdk`

## Key Integration References

- Developer docs host: `https://developer.whisperspace.com`
- Character schema endpoint: `https://rules-api.whisperspace.com/character-api/schema.json`
- Rules metadata: `https://rules-api.whisperspace.com/rules-api/latest/meta.json`
- Calc schema index: `https://rules-api.whisperspace.com/rules-api/calc/schemas/index.json`
- Canonical schema file: `/hdd/sites/whisperspace/sdk/schema/character-record.v1.json`

## Current Contract Notes

- Character record source of truth is `CharacterRecordV1` in the shared SDK/schema package.
- Core character attributes in schema v1 are `phys`, `ref`, `soc`, and `ment`.
- Character API auth is cookie/CSRF based for browser clients.
- The root workspace command surface now lives at `/hdd/sites/whisperspace`, not inside `rules-api`.

## Update Discipline

When this repo is refreshed, keep it focused on:
- public entrypoints and environment expectations
- API endpoints and shared contract references
- auth expectations for browser and OBR clients
- release/build/deploy steps that match the real workspace
- known integration pitfalls and migration notes

If a real docs stack is added later, document the actual build command here and keep `dist/` current after changes.
