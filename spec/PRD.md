# PRD: GEO Share-of-Model Tracker

## Problem

Growth and product teams do not have a simple, reproducible way to measure brand visibility inside AI-generated answers. SEO rankings alone miss whether AI assistants mention, recommend, cite, or mischaracterize brands.

## Users

- Primary user: growth PM or digital product manager evaluating AI-mediated discovery.
- Secondary user: marketing/growth leader who needs a directional visibility baseline.
- Interview audience: hiring manager assessing AI-native PM judgment.

## Goals

- Create a repeatable prompt battery for one public category.
- Score AI answers consistently across engines.
- Publish a baseline that can be rerun monthly.
- Make the method reusable for any category or brand.

## Non-Goals

- No automation in v1.
- No claims of statistical certainty.
- No private company data or employer IP.
- No paid tooling dependency.

## Scope

### In Scope

- 50 curated prompts.
- Four engines: ChatGPT, Perplexity, Gemini, Copilot.
- Manual raw response capture.
- Scoring rubric.
- Sheets dashboard structure.
- README and reproducibility guide.

### Out of Scope

- Browser automation.
- API-based evaluation.
- Automated sentiment classification.
- Proprietary brand performance claims.

## User Journey

1. PM chooses a public category.
2. PM runs the frozen prompt battery across engines.
3. PM captures raw outputs.
4. PM scores each answer using the rubric.
5. PM reviews dashboard and writes a short insight.
6. PM reruns monthly to track deltas.

## Metrics

| Metric | Why it matters | Baseline | Target |
|---|---|---:|---:|
| Share of Model | Measures whether the brand appears | TBD | Establish baseline |
| Recommendation Rate | Measures active preference | TBD | Establish baseline |
| Citation Quality | Measures source-backed reliability | TBD | Establish baseline |
| Sentiment | Measures favorability | TBD | Establish baseline |

## Launch Criteria

- [ ] Golden 50 prompts frozen.
- [ ] Scoring rubric frozen before scoring.
- [ ] At least one full engine baseline captured.
- [ ] Dashboard or Sheets structure created.
- [ ] README and `REPRODUCE.md` complete.
- [ ] AI-assistance disclosure included.
