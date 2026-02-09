# Whisperspace Developer Docs (developer.whisperspace.com)

## Purpose
Developer-facing documentation for APIs, SDK usage, and extension integration.

## Recommended Stack
- **VitePress** (Markdown-first, fast, static)
- Build output: `dist/`
- Serve static files via Apache

## Why This Stack
- Low maintenance, Markdown-native, excellent search.
- Easy to version and publish API docs.

## Build/Deploy (proposed)
```bash
npm install
npm run docs:build
```
Deploy by building from this project directory and serving `dist/` directly.

## Content Structure (suggested)
- `getting-started/`
- `api/`
- `sdk/`
- `obr/`
- `examples/`

## Notes
- Host: `developer.whisperspace.com`
- Add links to GitHub repos and live API endpoints.

## Canonical Character Schema
Source of truth:
- `whisperspace-sdk` `CharacterRecordV1`
- JSON schema file: `/hdd/sites/stuartpringle/whisperspace-sdk/schema/character-record.v1.json`
- Schema endpoint: `https://rules-api.whisperspace.com/character-api/schema.json`

Usage:
- All clients should validate locally with `validateCharacterRecordV1`.
- All servers should validate against the canonical JSON schema file.

Attributes (v1):
- `phys`, `ref`, `soc`, `ment`

Skills (v1):
- Map of `skillId -> rank`
  - Skill IDs come from `https://rules-api.whisperspace.com/latest/skills.json`

Identity (v1):
- `name`, `background`, `motivation`

Gear data sources:
- Weapons: `https://rules-api.whisperspace.com/latest/weapons.json`
- Armour: `https://rules-api.whisperspace.com/latest/armour.json`
- Items: `https://rules-api.whisperspace.com/latest/items.json`
- Cyberware: `https://rules-api.whisperspace.com/latest/cyberware.json`
- Narcotics: `https://rules-api.whisperspace.com/latest/narcotics.json`
- Hacking gear: `https://rules-api.whisperspace.com/latest/hacking_gear.json`

Inventory item types:
- `item`, `cyberware`, `narcotics`, `hacker_gear`
