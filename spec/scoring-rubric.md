# Scoring Rubric

Freeze this rubric before scoring raw responses.

## Unit of Scoring

One row equals one model response to one prompt.

## Required Fields

| Field | Description |
|---|---|
| Date | Date response was captured |
| Engine | ChatGPT, Perplexity, Gemini, or Copilot |
| Prompt ID | Stable prompt identifier |
| Prompt text | Exact prompt used |
| Brand/entity mentioned | Brand or entity name |
| Raw answer link/path | Location of captured answer |
| Notes | Human scoring notes |

## Score Fields

| Dimension | Score | Rule |
|---|---:|---|
| Mention | 0/1 | 1 if the brand/entity appears in the answer |
| Recommendation | 0/1/2 | 0 absent, 1 neutral mention, 2 explicit recommendation/preference |
| Citation quality | 0/1/2 | 0 no source, 1 weak/general source, 2 credible specific source |
| Sentiment | -1/0/1 | Negative, neutral, or favorable framing |
| Specificity | 0/1/2 | 0 vague, 1 somewhat specific, 2 concrete attributes/use cases |

## Calculated Metrics

- Share of Model = prompts with mention / total prompts.
- Recommendation Rate = prompts with recommendation score 2 / total prompts.
- Average Citation Quality = average citation quality score.
- Average Sentiment = average sentiment score.
- Average Specificity = average specificity score.

## Scoring Notes

- Do not infer beyond the answer text.
- If an answer lists many brands with no preference, score recommendation as 1.
- If an answer recommends a brand for a specific use case, score recommendation as 2.
- If citations are inaccessible or generic, score citation quality as 1 at most.
- Keep screenshots or text captures for auditability.
