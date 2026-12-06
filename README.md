# Pixel Forge

A static mini-game site with an optional Gemini-powered game creator.

## Run locally

Open `index.html` to play the built-in games. The AI game creator calls `/api/generate`, which needs a serverless runtime and a Gemini API key.

## Deploy to Vercel

1. Import `jboy2050/pixel-forge-563920` at [vercel.com/new](https://vercel.com/new).
2. In the Vercel project, open **Settings → Environment Variables** and add `GEMINI_API_KEY` with your Google AI Studio key. Keep it server-side; never add it to `index.html` or commit it.
3. Optionally add `GEMINI_MODEL` (defaults to `gemini-2.5-flash`).
4. Redeploy after adding environment variables. Vercel automatically deploys the `api/generate.js` function at `/api/generate`.

The generated game is shown in an iframe sandbox with scripts enabled but without same-origin access. The API route limits prompts to 500 characters and generated HTML to 30,000 characters.
