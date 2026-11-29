# fefw-mods

Curated mod registry for the `fefw-recomp` launcher's **Mods → Browse → Featured** tab.

The launcher reads `index.json` from `https://raw.githubusercontent.com/metrist38/fefw-mods/main/index.json`.

## Adding a mod

### 1. Feature a GameBanana mod (recommended when hosted on GameBanana)
```json
{
  "gamebanana_id": 745602
}
```
The launcher pulls the live title, author, version, screenshots, description, and download files from GameBanana, marks it as **Featured**, and deduplicates it from the GameBanana feed below. You can optionally override `name`, `summary`, `description`, or `category`.

### 2. Host a custom mod (e.g. GitHub Releases)
```json
{
  "id": "my-mod",
  "name": "My Mod",
  "author": "AuthorName",
  "version": "1.0.0",
  "category": "Gameplay",
  "summary": "Short 1-2 line summary shown on the Browse card.",
  "description": "Full plain-text description shown in the detail modal.",
  "thumbnail_url": "https://raw.githubusercontent.com/metrist38/fefw-mods/main/thumbs/my-mod.jpg",
  "screenshots": [],
  "page_url": "https://github.com/author/my-mod",
  "updated_at": 1794960048,
  "files": [
    {
      "id": "main",
      "name": "my-mod-v1.0.0.zip",
      "url": "https://github.com/author/my-mod/releases/download/v1.0.0/my-mod-v1.0.0.zip",
      "size_bytes": 1234567,
      "sha256": "optional-lowercase-sha256",
      "description": "Recommended"
    }
  ]
}
```
