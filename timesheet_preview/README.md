# Project Resource Timesheet — Preview Package

This archive contains a ready-to-deploy static preview of the **Project Resource Timesheet** single-file web app.

Included files:
- `index.html` — The complete single-page app (TailwindCSS + Firebase + optional Gemini integration).
- `vercel.json` — Minimal config for deploying to Vercel (static).
- `README.md` — This file.

## Quick notes BEFORE deploying
1. **Update Firebase config inside `index.html`:**
   Replace the `FIREBASE_CONFIG` object values with your project's credentials from the Firebase console (apiKey, projectId, appId, etc.).

2. **(Optional) Enable Gemini Analysis:**
   - Open `index.html` and set your Generative API key in the `callGeminiAPI` function (`apiKey` variable).
   - The app tries to call Gemini's endpoint; ensure your key has the correct permissions and quota.

3. **Admin Key:**
   - Default admin key is `companyadmin`. Change it in `index.html` if you want.

## Deploy options

### A) Deploy to Vercel (Recommended)
1. Create a new GitHub repo and push `index.html` to the main branch.
2. Go to https://vercel.com/new → Import from GitHub → select the repo.
3. Set framework to "Other" and Root/Output directories to `.` if asked.
4. Deploy. Your site will be available at `https://your-project.vercel.app`.

Or, drag-and-drop this folder to Vercel's "Import Project" UI (zip upload).

### B) GitHub Pages (Quick)
1. Upload `index.html` to `main` branch of a GitHub repo.
2. In repo Settings → Pages → set source to `main` and `/ (root)`.
3. Save → Site will appear at `https://<username>.github.io/<repo>/`.

## Local dev (quick)
```bash
# unzip the package and serve with a simple static server (Python 3)
python -m http.server 8000
# open http://localhost:8000 in your browser
```

## Need help?
Tell me whether you want:
- A ZIP to download (already created below), or
- I can push these files to a new GitHub repo for you (I will provide exact git commands to run locally).
