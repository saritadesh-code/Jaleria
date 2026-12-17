# Jaloria — Water Memory Project

**Jaloria** is an interactive, multilingual web experience that celebrates the stories, memories, and cultural significance of water across the **22 Scheduled Languages of India**.

Visitors select any language from a grid of illustrated pastel cards, and the entire site dynamically shifts its **color palette, typography, SVG water artwork, and localized text** to match.

---

## Features

- **22 Official Indian Languages:** Assamese, Bengali, Bodo, Dogri, Gujarati, Hindi, Kannada, Kashmiri, Konkani, Maithili, Malayalam, Manipuri, Marathi, Nepali, Odia, Punjabi, Sanskrit, Santali, Sindhi, Tamil, Telugu, and Urdu (with RTL layout support for Kashmiri, Sindhi, and Urdu).
- **Dynamic Watercolour Themes:** Each language swaps the CSS theme (`--bg`, `--soft`, `--mid`, `--deep`), custom SVG water scene, local word for water, and a regional Indian water fact.
- **Interactive Scene Builder:** Visitors choose what lives in their water scene (lotus, fish, boat, moon, rain, birds) with choices persisted in `localStorage`.
- **Release a Memory:** Float a written water memory across the animated sea.
- **Future Plans Roadmap:** Dedicated section outlining Jaloria's 6-phase expansion plan (persistent archive, interactive river map, oral histories, school kits, offline PWA, and open-source collaboration).

---

## Project Structure

```text
Jaloria/
├── index.html          # Complete app (HTML, CSS, JS, 22 Indian languages & SVG scenes)
├── img/
│   ├── beach.jpg       # Aerial turquoise sea header photo
│   ├── logo.png        # Jaloria project logo
│   └── water.jpg       # Clear shallow water photo
├── .gitignore
└── README.md
```

---

## Getting Started

No build step or external dependencies are required.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/jaloria.git
   cd jaloria
   ```
2. **Open locally:**
   Double-click `index.html`, or serve it with Python:
   ```bash
   python3 -m http.server 8000
   ```
   Then open `http://localhost:8000` in your browser.

### Deploy on GitHub Pages
1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.

---

## Future Plans

- **Phase 1 (Q1 2027) — Persistent Memory Archive:** Cloud database for saving and sharing water memories by language and region.
- **Phase 2 (Q2 2027) — Interactive River & Water Map:** Clickable map of India linking memories to local rivers, lakes, and stepwells.
- **Phase 3 (Q3 2027) — Audio & Oral Histories:** Voice recording submissions for elders, students, and folk songs about rain and water.
- **Phase 4 (Q4 2027) — School & Classroom Kits:** Printable multilingual activity sheets and conservation guides.
- **Phase 5 (2028) — Offline-First PWA:** Installable Progressive Web App for low-bandwidth regions.
- **Phase 6 (Ongoing) — Open Community Contributions:** Community translations and regional illustrations via GitHub.

---

## License

Open for educational, cultural, and non-commercial sharing.
