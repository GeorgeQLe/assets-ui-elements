# assets-ui-elements

Game UI elements (panels, buttons, cursors, badges, frames)

## Stats

- **Total assets**: 2553
- **License**: CC0-1.0 (all Kenney assets are public domain)
- **Source**: [kenney.nl](https://kenney.nl)

## Source Packs

| Pack | Assets | License | Link |
|------|--------|---------|------|
| Kenney Pixel Ui Pack | 36 | CC0-1.0 | [Link](https://kenney.nl/assets/pixel-ui-pack) |
| Kenney Ui Pack | 2553 | CC0-1.0 | [Link](https://kenney.nl/assets/ui-pack) |
| Kenney Ui Pack Rpg Expansion | 91 | CC0-1.0 | [Link](https://kenney.nl/assets/ui-pack-rpg-expansion) |
| Kenney Ui Pack Sci Fi | 1114 | CC0-1.0 | [Link](https://kenney.nl/assets/ui-pack-sci-fi) |

## Structure

```
assets-ui-elements/
├── assets/kenney/    # Organized by source pack
├── previews/         # Pack preview images
├── LICENSES/         # License files per pack
├── manifest.json     # Machine-readable asset index (2553 entries)
├── tags.json         # Genre, theme, style tags
└── README.md
```

## Usage

Browse `manifest.json` for the full asset index. Each entry includes:

```json
{
  "id": "kenney-<pack>/<asset-name>",
  "name": "Human Readable Name",
  "path": "assets/kenney/<pack>/...",
  "source": "Kenney <Pack Name>",
  "sourceUrl": "https://kenney.nl/assets/<pack>",
  "license": "CC0-1.0",
  "tags": [...],
  "fileType": "png|ogg|obj|..."
}
```

## License

All assets are **CC0-1.0** (Creative Commons Zero) — public domain, free for any use including commercial, no attribution required. See `LICENSES/` for original license files from each pack.
