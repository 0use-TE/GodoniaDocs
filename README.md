# Godonia docs

Public DocFX site for **Godonia** (Avalonia UI inside Godot 4).

| | |
|--|--|
| Site | https://0use-te.github.io/GodoniaDocs/ |
| Source of truth | Private repo [0use-TE/Godonia](https://github.com/0use-TE/Godonia) (`docs/`, `docfx/`, `index.md`) |
| Publish | From Godonia: `.\scripts\publish-docs.ps1` |

Do not edit markdown here and expect it to last — the next publish overwrites content synced from Godonia. Keep `LICENSE` in this repo.

API YAML under `api/` is generated locally from `Ouse.Godonia` (private source is not committed here). GitHub Actions only runs `docfx build`.
