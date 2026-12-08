# The Listening Room: Vaishnavi Singh's portfolio

An interactive 3D record-shop portfolio (Three.js, single HTML file, no build step).

## Files
- `index.html` — the whole site
- `assets/resume.pdf` — resume (linked from the top bar and cards)
- `assets/jpmorgan-swe-job-simulation.pdf` — certificate
- `assets/nishaan-preview.png`, `assets/manifest-preview.png` — project screenshots

## Deploy on Vercel
1. Put these files in a GitHub repo (for example replace the contents of `vaish1409/portfolio`).
2. On vercel.com choose Add New, Project, import the repo.
3. Framework preset: Other. Leave build command and output directory empty. Deploy.

## Deploy on GitHub Pages
Push the files to the repo root, then Settings, Pages, Deploy from branch `main` / root.

## Editing content
All text lives in the `const D={...}` block near the top of the script: projects, skills, education, certificates.
To add a demo video to a project, put the file in `assets/` and add `v:"assets/yourvideo.mp4"` to that project.

## Guide agent
The "Ask my guide" button (bottom-left) answers questions about each project, skills, education and contact, and offers buttons that open the right card. "Take the tour" flies the camera through every object with a short explanation.
It works with no setup, using answers built from the data block.
Optional real AI: add `ANTHROPIC_API_KEY` in Vercel environment variables, then set `const CHAT_API="/api/chat";` in `index.html`. The `api/chat.js` function is Vercel-only (not GitHub Pages) and falls back to the built-in answers if it fails.
