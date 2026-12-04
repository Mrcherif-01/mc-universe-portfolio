# MC AI — setup guide

The portfolio frontend is ready to call a Gemini-backed endpoint. The Gemini API key must stay on the server, never in `index.html`.

## 1. Create a Gemini API key

1. Open https://aistudio.google.com/app/apikey
2. Create an API key.
3. Keep it private. Do not paste it into the HTML file or commit it to GitHub.

## 2. Deploy the Cloudflare Worker

1. Create or sign in to a Cloudflare account: https://dash.cloudflare.com/
2. Open **Workers & Pages** and create a Worker.
3. Replace its starter code with the contents of `mc-ai-worker.js` and deploy it.
4. Open the Worker **Settings → Variables and Secrets**.
5. Add `GEMINI_API_KEY` as a **Secret** and paste the key from Google AI Studio.
6. Add `ALLOWED_ORIGIN` as a plain-text variable. Set it to the origin of your GitHub Pages site, for example `https://mrcherif-01.github.io` (no path and no trailing slash). Use your actual published domain.
7. Save and redeploy if Cloudflare asks.

The Worker uses Google's Gemini 3.8 Flash `generateContent` endpoint. The API key is sent from the Worker to Google in the `x-goog-api-key` header.

## 3. Connect the portfolio to the Worker

In `cherif_portfolio_enhanced.html`, find:

```js
const AI_ENDPOINT = "https://YOUR-CLOUDFLARE-WORKER.workers.dev";
```

Replace the URL with your deployed Worker URL, for example:

```js
const AI_ENDPOINT = "https://mc-ai.your-account.workers.dev";
```

Save the HTML file and upload/commit it to your GitHub Pages repository.

## 4. Test

Open the live portfolio → Explore Universe → AI Assistant. Try:
- `Give me a professional introduction to Cherif.`
- `Explain Eventify's architecture.`
- `Which documented skills are relevant to a software developer internship?`

The assistant falls back to the local portfolio answers if the Worker is not configured or Gemini is temporarily unavailable.

## Security notes

- Never put `GEMINI_API_KEY` in browser JavaScript or GitHub.
- Set `ALLOWED_ORIGIN` to your exact website origin.
- Configure Cloudflare rate limiting / abuse protection for the Worker before sharing it publicly. CORS restricts browser origins but is not authentication and does not stop direct scripted requests.
- Check Google AI Studio usage and quota settings.