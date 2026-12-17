https://mrcherif-01.github.io/mc-universe-portfolio/
# MC Universe — Interactive 3D Portfolio

A single-page interactive 3D portfolio for Mohamed Cherif Ben Amara, with an AI portfolio assistant frontend and a Cloudflare Worker backend.

## GitHub Pages

1. Create a **public** repository named `mc-universe-portfolio`.
2. Upload `index.html` to the repository root.
3. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be published at `https://YOUR-GITHUB-USERNAME.github.io/mc-universe-portfolio/`.

## AI assistant

The browser frontend is prepared to call `mc-ai-worker.js`, but Gemini is not active until the Worker is deployed and configured. Follow [SETUP.md](SETUP.md).

**Security:** Never commit a Gemini API key. Configure it as the Cloudflare Worker secret `GEMINI_API_KEY`. Set `ALLOWED_ORIGIN` to the exact GitHub Pages origin.
