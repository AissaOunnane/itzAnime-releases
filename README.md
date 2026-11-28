# itzAnime — Releases

Public release channel for the itzAnime desktop app.

- `latest.json` — the version manifest the app reads to check for updates.
- GitHub **Releases** — installers for Windows, Linux and macOS.

## Manifest format

```json
{
  "version": "0.1.0",
  "channel": "stable",
  "released_at": "2026-11-28",
  "notes": "What changed in this release.",
  "assets": {
    "windows": { "url": "https://...", "sha256": "..." },
    "linux":   { "url": "https://...", "sha256": "..." },
    "macos":   { "url": "https://...", "sha256": "..." }
  }
}
```

Bump `version` and the asset URLs, then attach the built installers to a GitHub
Release tagged `v<version>`.
