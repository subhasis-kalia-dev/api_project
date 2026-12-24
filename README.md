# AI Web Summarizer - Frontend

Paste a web page's address and get a one-paragraph AI summary.

**Live demo:** https://subhasisapi.netlify.app

This is the React page. The API is in [api_project_backend](https://github.com/subhasis-kalia-dev/api_project_backend).

## How it works

1. You enter a web address.
2. The page sends it to the backend's `POST /summarize`.
3. The backend reads the page, asks OpenAI for a summary and returns it.

## Run locally

Needs Node.js 20.19+ or 22.12+. Start the [backend](https://github.com/subhasis-kalia-dev/api_project_backend) first.

```bash
git clone https://github.com/subhasis-kalia-dev/api_project.git
cd api_project
npm install
npm run dev
```

Then open the address it prints, usually http://localhost:5173.

## Settings

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_BACKEND_URL` | `http://localhost:8000` | Backend address, without `/summarize` |

Vite reads this when it builds the site, so rebuild after changing it. On Netlify, set it in the site's environment variables.

## Built with

React, Vite, Netlify
