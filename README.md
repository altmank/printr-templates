# printr-templates

Label templates for **PrintR**, the label app for the REEKON P1L thermal label printer. The PrintR desktop and Android apps sync from this repo.

Format: `p1l-registry/1`. `index.json` is generated, so never edit it by hand. Layout:

| Path | What |
|---|---|
| `registry.json` | Name and categories (hand-edited) |
| `templates/<category>/<slug>.json` | Templates (`p1l-template/1`), id `<category>/<slug>` |
| `components/<group>/<name>.json` | Reusable components (`p1l-component/1`) |
| `layouts/<name>.json` | Zone layouts (`p1l-layout/1`) |
| `previews/<id>.png` | 1-bit thumbnails, rendered by the build |
| `index.json` | Manifest with SHA-256 per file (generated) |

## Contributing
Open a PR with your template file(s). Run `registry build` from the PrintR repo just before you commit, then include the previews and `index.json` it produces:

```
pnpm --dir app/core registry build <path-to-this-repo>
```

Rules:
- Templates are blank: no samples, and no filled-in defaults for text, number or date fields.
- Fields may ask for contact details (name, address, phone), but any example text must be obvious dummy data: "Jane Doe", "123 Example St, Springfield", 555-0100–0199, example.com emails.
- `meta.author` (your GitHub login), `meta.license: "CC0-1.0"` and `meta.version` are required.

## Licences
- Templates, components, layouts and previews: **CC0 1.0** (see `LICENSE`).
- Icons are referenced by Iconify id and drawn by the app. No icon artwork is stored here. The icon sets keep their own licences: Lucide (ISC), Tabler Icons (MIT), Material Design Icons (Apache-2.0).
- Fonts are referenced by id and bundled with the app (SIL Open Font License 1.1): Inter, Barlow Condensed, Oswald, Archivo Black, JetBrains Mono, Roboto Slab, Nunito.
