# Company search

Search 600 made-up companies by name, former name or company number, even with small spelling mistakes.

**Live:** https://shoeb63.github.io/company-search/

## Features
- Typo-tolerant search with a short reason for each match
- Side-by-side compare for companies that share a name
- State and status filters, with one-tap narrowing for long result lists
- Help when nothing matches
- CSV download of the full list or current results
- Light and dark mode, works on phone and laptop

## How it works
The page loads `companies.csv` in the browser. Words like "Private" and "Limited" are ignored. Each query is compared with current and former names using edit distance, so swapped or wrong letters still match. Results are ranked by match score.

## Run locally
    python -m http.server
Then open http://localhost:8000

## Limits
- All records load in the browser. A real register with lakhs of companies would need server-side search.
- There are no automated tests in this repository.

## Built with
HTML, CSS and JavaScript. Code written with Claude; AI chats are in `ai-chats/`.
