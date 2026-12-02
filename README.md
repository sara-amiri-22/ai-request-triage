# AI Request Triage

An automation that takes the first pass on incoming client requests for a small B2B services company: it reads each email or web form, pulls out the key details, logs it in Airtable, assigns it to the right person and drafts a reply for the team to review.

> **Status:** In progress. This README will become the full case study (problem, approach, results, demo) as the project is built.

## The problem

A 15-person company receives 30–50 client requests a day by email and web form. Each one is read, logged in Airtable, assigned and answered by hand. It takes hours every day, and requests slip through.

## The approach

- The AI only handles language tasks: extracting details and drafting replies.
- Code and Airtable rules make every decision, such as who gets the request.
- Every AI output is validated. Anything unclear is flagged for a person, never guessed.
- Nothing is sent automatically. The team reviews every draft.

## Stack

- **n8n** for the workflow
- **Airtable** as the database
- **LLM API** with structured (JSON) output
- **Gmail** and a **Tally** web form as inputs
- **Python** for data migration and the test harness

## Repo structure

```
docs/        Setup guide, team guide, architecture
workflows/   Exported n8n workflow JSON files
prompts/     Versioned prompts
schemas/     JSON schema the AI output must match
airtable/    Schema description and before/after screenshots
test-data/   Fake requests with expected answers
eval/        Test harness and results reports
```

## Progress

- [ ] Phase 0: Setup
- [ ] Phase 1: Fictional company and team
- [ ] Phase 2: Airtable cleanup
- [ ] Phase 3: Test dataset
- [ ] Phase 4: Pipeline
- [ ] Phase 5: Reliability
- [ ] Phase 6: Testing and results
- [ ] Phase 7: Docs and demo
