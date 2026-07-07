# Reproduce the GEO Share-of-Model Tracker

## Requirements

- Browser access to ChatGPT, Perplexity, Gemini, and Copilot.
- Spreadsheet tool such as Google Sheets.
- Screenshot or text capture tool.
- No paid APIs required.

## Steps

1. Open `prompts/golden-50.md`.
2. Open `spec/scoring-rubric.md` and do not change it during a scoring cycle.
3. For each engine, run prompts GEO-001 through GEO-050.
4. Save each raw response as text or screenshot in `raw-responses/`.
5. Score each response using the rubric.
6. Calculate Share of Model, Recommendation Rate, Citation Quality, Sentiment, and Specificity.
7. Capture dashboard screenshots in `assets/`.
8. Write a short insight and update `CHANGELOG.md`.

## Spreadsheet Columns

- Date
- Engine
- Prompt ID
- Prompt text
- Raw response path
- Mentioned brands/entities
- Mention score
- Recommendation score
- Citation quality score
- Sentiment score
- Specificity score
- Notes

## Validation

- Rerun 5 random prompts after scoring to check whether answer volatility changes the conclusion.
- Keep scoring notes for ambiguous cases.
- Do not compare different months if the prompt battery or rubric changed.
