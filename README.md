# GEO Share-of-Model Tracker

A reproducible manual tracker for measuring how AI answer engines mention, recommend, cite, and describe brands in a public category.

## Problem

Search visibility is no longer limited to blue links. People increasingly ask AI assistants for recommendations, comparisons, and how-to guidance. PMs and growth teams need a practical way to measure whether a brand appears in those answers and whether the answer is favorable, specific, and source-backed.

## Approach

This project starts with a public category-level baseline for decorative paints in India. It uses a curated 50-prompt battery across common discovery intents, a frozen scoring rubric, and a simple dashboard structure that can be recreated in Sheets.

AI is used to draft prompt variants, critique the rubric, and pressure-test the dashboard. Human judgment is used to choose the category, curate the final prompts, freeze the scoring rules, and interpret the results.

## Demo

- Dashboard: TBD
- Screenshots: `assets/`
- Raw responses: `raw-responses/`

## Metrics

| Metric | Baseline | After | Notes |
|---|---:|---:|---|
| Share of Model | TBD | TBD | Percent of prompts where a brand is mentioned |
| Recommendation Rate | TBD | TBD | Percent of prompts where a brand is recommended |
| Citation Quality | TBD | TBD | Source-backed answer quality |
| Sentiment | TBD | TBD | Favorability in generated answer |

## What I Would Do Next

- Rerun the same prompt battery monthly.
- Compare model-to-model differences.
- Add category-specific source quality checks.
- Test whether structured content changes affect future Share-of-Model.

## Repository Map

- `prompts/golden-50.md` - Frozen prompt battery.
- `spec/PRD.md` - Product framing and requirements.
- `spec/scoring-rubric.md` - Scoring logic.
- `REPRODUCE.md` - Replication steps.
- `DECISIONS.md` - Dated judgment log.
- `CHANGELOG.md` - Monthly rerun notes.

---

Built with ChatGPT/Claude-style AI assistance. My contribution: product framing, prompt curation, scoring design, measurement decisions, and final quality bar.
