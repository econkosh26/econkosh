# EconKosh

Free toolkit for economists in India: https://econkosh.pages.dev

## Pages

| Path | Page |
| --- | --- |
| `/` | EconKosh toolkit (analysis reports, navigator, charts, Table 1, calculators, data, recipes, journals, NET/SET, interview) |
| `/jobs/` | Jobs, internships and admissions |
| `/events/` | Academic events: conferences, paper and poster presentations, competitions |

Each page is a single self-contained `index.html`. No build step is needed.

## Data that updates daily

| File | What it holds |
| --- | --- |
| `jobs/notices.json` | Jobs, internships, admissions and exams |
| `events/events.json` | Conferences, calls for papers, workshops and competitions |

A scheduled task checks for new notices every morning (India time), edits these two files and commits them to this repository. Cloudflare Pages redeploys the site automatically after each commit.

Only these two files change during daily updates. Page design changes are made separately.

## Cloudflare Pages settings

- Framework preset: None
- Build command: (leave empty)
- Build output directory: `/`
- Production branch: `main`

`_headers` stops browsers from caching the two data files, so visitors always see the latest notices.
