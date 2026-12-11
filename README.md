# Data Radar

A daily, mobile-first news page for data management and BI teams: short bilingual (Arabic/English) cards covering data engineering, architecture, databases, BI, governance, AI applied to data work, banking, and Saudi data news.

No server. GitHub Actions runs a Python collector every morning, commits JSON to this repo, and GitHub Pages serves a single `index.html`.

## How it works

1. **Collect**: vendor and expert blogs over RSS (Databricks, Snowflake, AWS Big Data, Google Cloud Data Analytics, Microsoft Fabric, Power BI, SQLBI, SAP Community, PostgreSQL, DuckDB and more), Google News queries in English and Arabic, Hacker News, and rising GitHub repositories.
2. **Deduplicate**: by URL, by title, against a 14-day memory, then one model pass over titles.
3. **Score and summarize**: Claude Haiku writes a title, summary, and "why it matters" in both languages, assigns a category, and scores relevance from 0 to 5. Items below 3 are dropped.
4. **Publish**: the day is written to `data/` and the page reads it.

## Categories

Engineering, Architecture, Databases, BI, Governance, AI for Data, Learn, Banking, Saudi.

## Setup for a fork

1. Add an `ANTHROPIC_API_KEY` secret under Settings → Secrets and variables → Actions.
2. Enable GitHub Pages on the `main` branch (root).
3. Run the "Daily Data Radar" workflow once from the Actions tab.

## Customize

- Sources, filters, and limits: `collector/sources.json`
- Reader profile, categories, and scoring rules: the `SYSTEM` prompt in `collector/collect.py`
- Category names shown on the page: `PILLAR_AR` and `PILLAR_EN` in `index.html`

## Run locally

```bash
pip install -r collector/requirements.txt
python collector/collect.py --no-llm
```
