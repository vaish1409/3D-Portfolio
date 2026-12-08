# Deploy guide

## 1. Create a new repo (keeps your old portfolio untouched)
1. GitHub > New repository > name it `listening-room`, Public, Create.
2. Click "uploading an existing file". Drag in everything from this folder EXCEPT the `docs/` folder (optional): `index.html`, `assets/`, `api/`, `README.md`.
3. Commit changes.

## 2a. GitHub Pages (no extra account)
Settings > Pages > Deploy from a branch > `main` / root > Save.
Live in about a minute at `https://vaish1409.github.io/listening-room/`.

## 2b. Vercel
Import the repo, Framework preset "Other", leave build command and output directory empty, Deploy.

## 3. Test after deploying
- Enter the room; open all five CD players and the guitar, piano, mic, drum, monitor.
- Try the guide and the tour; try Quick view and switch back to 3D view.
- Click Resume, every "Open live project", "View code" and "Watch demo video" button.
- Open it on your phone.
- Open the Drive video links in a private window (must say "Anyone with the link can view").

## Notes
- Video files are in `assets/videos/` (about 11 MB total). GitHub's web upload limit is 25 MB per file, so all are fine.
- Manifest and Contract Service run on free hosting and may take up to a minute to wake.
- Optional real-AI guide: only on Vercel. Add `ANTHROPIC_API_KEY` in Environment Variables, then set `const CHAT_API="/api/chat";` in `index.html`. Not needed.
