# AI Response Evaluation Dashboard (Work in Progress)

A Power BI dashboard that visualizes structured evaluations of AI-generated responses. This project applies the same rubric-based evaluation approach used in professional AI evaluation work - scoring accuracy, relevance, clarity, completeness, and instruction following - to a small dataset I created myself for practice.

**Important:** all data in this project is self-created practice data. No employer or client task data, prompts, or screenshots are used.

## Example evaluation
![Practice evaluation example](screenshots/evaluation-example.png)

## Status
- [x] Evaluation rubric template (`AI_Evaluation_Rubric_Template.csv`)
- [x] Practice dataset with 30 scored items (`AI_Evaluation_Practice_Dataset.csv`)
- [ ] Build Power BI visuals: average score by criterion, pass/fail rate, error-type breakdown, preferred-response rate
- [ ] Add dashboard screenshots
- [ ] Write findings summary

## Rubric
Each response is scored 1-5 on:
- Accuracy
- Relevance
- Clarity
- Instruction following
- Completeness

Each item also records overall pass/fail, the preferred response, an error type (hallucination, instruction miss, incomplete, unclear, format error, spatial error), and 2-3 sentences of reasoning.

## Tools
- Microsoft Power BI
- Excel / CSV for scoring data

## What this demonstrates
- Rubric-based LLM evaluation and response ranking
- Error analysis for AI outputs (hallucinations, instruction misses, format errors)
- Turning evaluation data into clear dashboards for model-improvement decisions
