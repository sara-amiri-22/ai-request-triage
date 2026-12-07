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
- **OpenAI API** with structured (JSON) output
- **Supabase** (Postgres + pgvector) for the knowledge base that replies are grounded in
- **Gmail** and a **Tally** web form as inputs
- **Miro** for requirements and architecture diagrams
- **Python** for data migration and the test harness

## Repo structure

```
docs/             Requirements, setup, team guide, deployment, credentials, learning log
docs/status/      Weekly status updates
docs/miro/        Exported Miro board images
workflows/        Exported n8n workflow JSON files
prompts/          Versioned prompts
schemas/          JSON schema the AI output must match
airtable/         Schema description and before/after screenshots
knowledge-base/   Company facts that replies are grounded in
test-data/        Fake requests with expected answers
eval/             Test harness and results reports
```

## Progress

- [x] Phase 0: Setup
- [ ] Phase 1: Company, requirements and knowledge base
- [ ] Phase 2: Airtable cleanup and knowledge base search
- [ ] Phase 3: Test dataset
- [ ] Phase 4: Pipeline and deployment
- [ ] Phase 5: Reliability and grounding
- [ ] Phase 5B: Team assistant agent
- [ ] Phase 6: Testing and results
- [ ] Phase 7: Docs, walkthrough and sign-off
