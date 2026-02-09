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
