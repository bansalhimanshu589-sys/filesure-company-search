# FileSure Company Search

A responsive company directory search built for the FileSure project brief.

## Features
- Searches current company names, previous names, and company numbers.
- Fuzzy matching powered by Fuse.js to handle spelling mistakes.
- Filters by state and company status.
- Shows company number, previous name (when present), state, incorporation date, status, and paid-up capital.
- Helpful empty state with suggestions.
- Responsive layout for desktop and mobile.
- Uses the supplied 600-row `companies.csv` dataset.

## Run locally
Because the app fetches a CSV file, serve the folder with a local web server:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy
Push `index.html` and `companies.csv` to a public GitHub repository. In Vercel, import the repository and deploy using the default static settings. No build command is needed; the output directory is `.`.

## Architecture
- `index.html`: UI, filters, rendering, and search orchestration.
- `companies.csv`: source dataset.
- Papa Parse: CSV parsing in the browser.
- Fuse.js: weighted fuzzy search across company name, old name, and company number.

## Checks to perform
1. Search a full or partial company name.
2. Misspell a company name slightly and verify a likely match appears.
3. Search a company number.
4. Search a previous name from the CSV.
5. Combine state and status filters.
6. Search a nonsense term and inspect the empty state.
7. Test a very long query and a narrow mobile viewport.

## Data note
This is a demonstration built from the supplied synthetic dataset. It is not an official MCA lookup service.
