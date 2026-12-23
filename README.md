# Aman Kumar · portfolio

Personal portfolio of a forward deployed engineer: AI systems where the model writes the words and code makes the decisions. One static page, no build step.

## What's on it

- **Talk me into a bigger payout:** a small in-page demo of the site's thesis. The amount comes from a sample claim record; nothing typed in the chat can reach it. No model runs, and the page says so.
- **Proof:** the RAGnarök claims assistant's live results (110/110 kit points, 38/39 grid, p95 1,296 ms, 0 errors), taken from the project's `SCORECARD.md` and `eval/live_metrics.json`.
- **Projects:** RAGnarök, hackathon-harness, FDE Case Studio, SetuHaul, Biomedical hybrid RAG, plus programme work (CloudServe, Bellcourt, Sahyog Care). Each card says what is live, what is measured and what is not.
- **Experience, education and contact.**

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy (GitHub Pages)

```bash
git init && git add . && git commit -m "Portfolio site"
git remote add origin https://github.com/amankumar1456/amankumar1456.github.io.git
git push -u origin main        # Settings > Pages > Deploy from branch: main
```

## Project structure

```
.
├── index.html   # the whole site: HTML, CSS and a small script with the project data
└── README.md
```

## Editing

Project cards live in the `main` and `side` arrays near the end of `index.html`. Keep every number traceable to its source repo or report, and keep the caveat line on each card.

Fonts: Space Grotesk and Inter from Google Fonts.
