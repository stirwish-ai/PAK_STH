# Study Hub 2.0 — Complete Offline Study & Exam App

All-in-one Pakistan Cambridge-track study PWA (Nursery → Class 7 → O-Level / IGCSE → AS & A-Level) with:
- Full syllabus browser, 25+ practice questions per topic, and past-paper drills
- Voice lessons (Web Speech API), timed quizzes, mixed mock exams, lab formulas, crosswords, SM-2 notes, and printable mark schemes
- **11. Books & Past Papers** hub with direct links to official syllabi, digital books/notes, and past-paper archives (PapaCambridge, PapersDaddy, CAIE Notes Official, Save My Exams, Oxford Owl, Khan Academy, and more)

## Files Included
- `index.html` — Complete self-contained application (HTML, CSS, JS)
- `manifest.json` — PWA install manifest
- `sw.js` — Service worker for offline caching (`studyhub-v2-release-2`)
- `icon-192.png` — App icon (192×192 PNG)
- `icon-512.png` — App icon (512×512 PNG)
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `.github/workflows/pages.yml` — Automated GitHub Pages deployment workflow

## How to Run Locally
Open `index.html` directly in any modern browser, or run a local server for full PWA/service-worker support:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## How to Deploy on GitHub Pages
1. Upload all files (including hidden `.nojekyll` and `.github/workflows/pages.yml`) to the root of a GitHub repository.
2. Push to the `main` branch.
3. In **Settings → Pages**, set **Source** to **GitHub Actions**.
