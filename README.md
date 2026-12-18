# Watermark Research Map (`wm-map`)

Updated: 2026-12 (+316 papers).

An interactive, zero-dependency, single-file literature map for exploring **2,030 research papers** across **16 subfields** of LLM watermarking, model fingerprinting, provenance tracking, and related areas.

- **Live Demo (Cloudflare Pages):** https://wm-map.pages.dev/
- **Live Demo (GitHub Pages):** https://miluaaaaa.github.io/wm-map/

## Key Features

- **Instant Full-Text Search (`Ctrl+F` / `/`)**: Search across paper titles, authors, and Chinese TLDR summaries with ranked dropdown results, keyboard navigation (`↑` / `↓` / `Enter` / `F3`), and one-click distribution overview.
- **Neighborhood Exploration**: Click any paper to inspect its summary, metadata, arXiv/DOI link, and top-K (`5` / `8` / `15`) nearest neighbors on the map, with cluster distribution bars and cross-cluster filtering.
- **Multi-Color Pinning (Right-Click / 📌)**:
  - **Left-click**: Inspect a paper's details without losing your pinned reference frame.
  - **Right-click** (on canvas dots, title pills, neighbor cards, or search results): Pin or unpin papers with distinct colors (up to 8 distinct colors cycling).
  - **Persistent Range Circles & Ranks**: Every pinned paper retains its own colored dashed neighborhood circle, spokes, and `#1..#K` on-canvas rank labels simultaneously.
  - **Joint / Intersection Neighborhood**: When 2 or more papers are pinned, toggle **多钉交叉 (Joint Neighborhood)** to discover papers positioned close to *all* pinned targets at once, or click **总览图钉** to frame all pins in view.
- **Single-File & Zero Dependencies**: Pure HTML5 Canvas + vanilla CSS/JS. Open `index.html` directly in any modern browser or host on any static file service.

## Local Usage

Clone the repository and open `index.html` directly in your browser, or serve it locally:

```bash
git clone https://github.com/miluaaaaa/wm-map.git
cd wm-map
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Controls

| Action | Behavior |
| --- | --- |
| **Left-click** paper / card | View paper details (keeps pinned anchor locked when pins exist) |
| **Right-click** paper / card | Pin or unpin paper with a distinct color |
| **Scroll / Drag** | Zoom and pan the map |
| **`Ctrl+F` or `/`** | Focus search input |
| **`Enter` / `Shift+Enter` / `F3`** | Step through search matches |
| **`Esc`** | Close dropdown / clear search / close drawer |

## License

MIT License. See [LICENSE](./LICENSE) for details.
