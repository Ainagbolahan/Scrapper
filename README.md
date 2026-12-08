# Web Listing Finder

Type what you want to buy (any item, part or product). The app searches the web with SerpApi,
reads each result page, and uses Gemini to keep only listings that match. Results can be
downloaded as CSV.

## How it works
1. SerpApi returns candidate pages for your search queries.
2. Each page is downloaded and cleaned (trafilatura + BeautifulSoup).
3. Gemini extracts matching listings into structured fields.
4. The page shows results live; export them with "Download CSV".

## Environment variables
| Name | Required | Purpose |
|---|---|---|
| `SERPAPI_KEY` | yes | SerpApi key for web search |
| `GEMINI_API_KEY` | yes | Google Gemini API key |
| `GEMINI_MODEL` | no | Gemini model name (default `gemini-3.8-flash`). Model names get retired; change this if you see model errors |
| `MAX_URLS` | no | Max pages scanned per job (default 60) |

## Run locally
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export SERPAPI_KEY=...        # Windows PowerShell: $env:SERPAPI_KEY="..."
export GEMINI_API_KEY=...
uvicorn app:app --reload
```
Open http://127.0.0.1:8000

## Upload to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/<your-username>/tracer-engine-finder.git
git push -u origin main
```
Create the empty repository on github.com first. Never commit `.env` or real API keys.

## Deploy on Render
1. New > Blueprint, pick your GitHub repo (Render reads `render.yaml`).
2. When prompted, enter `SERPAPI_KEY` and `GEMINI_API_KEY`.
3. Deploy, then open the `.onrender.com` URL.

## Things to know
- Each 10 results per query costs one SerpApi search. The page shows an estimate before you run.
- Free Render services spin down after 15 minutes without inbound traffic, and scan results are
  kept in memory only, so a restart clears them. Download the CSV before leaving.
- Anyone with your site URL can start scans that use your API credits. Keep the URL private or
  add authentication before sharing it.
- Many marketplaces block automated requests; those pages show up as "unreadable".
- Check each target site's terms of service and robots.txt before scraping it.
