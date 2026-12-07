# Requirements: AI Request Triage for Brightline Digital

| | |
| --- | --- |
| **Client** | Brightline Digital (see [company profile](company.md)) |
| **Prepared by** | Sara Amiri |
| **Version** | 1.0 (draft) |
| **Status** | Awaiting client review |

## 1. Background

Brightline Digital receives 30–50 client requests a day by email and through its website contact form. Today a person reads each request, logs it in Airtable, decides who should handle it and writes a first reply. This takes several hours every day, and requests are sometimes missed or answered late.

The client has tried using ChatGPT prompts by hand. The results were inconsistent: correct sometimes, wrong other times.

## 2. Goals

1. Cut the time the team spends on incoming requests by at least half.
2. Make sure no request is lost or left without an owner.
3. Get urgent requests to the right person quickly.
4. Produce the same result for the same request, every time.

## 3. Stakeholders

| Who | Interest |
| --- | --- |
| Maya (Account manager) | Project sponsor; default owner for unclear requests; signs off the build |
| Omar, Lina, Karim, Nour | Receive assigned requests and review draft replies |
| Brightline's clients | Get fast, accurate replies |

## 4. Scope

**In scope**

- Reading new requests from the shared Gmail inbox and the website form (Tally)
- Extracting key details and logging them in Airtable
- Assigning each request to a team member using rules the team controls
- Drafting a reply grounded in Brightline's knowledge base, for a person to review
- Flagging anything the system can't handle confidently
- Cleaning up the existing Airtable base
- A team assistant that answers read-only questions about requests
- Testing, documentation and handover

**Out of scope**

- Sending replies automatically. A person always reviews and sends.
- Requests arriving by phone, WhatsApp or social media
- Changes to Brightline's website or client-facing systems
- Long-term hosting and support after handover (can be quoted separately)

## 5. Functional requirements

Priority uses MoSCoW: **Must** (the build fails without it), **Should** (important, but the build still works), **Could** (nice to have).

| ID | Requirement | Priority |
| --- | --- | --- |
| R1 | Every new email and form submission is processed automatically, without anyone starting it. | Must |
| R2 | The system extracts: company, contact name, contact email, summary, category, urgency. | Must |
| R3 | Category and urgency use only the fixed options in the company profile. | Must |
| R4 | A request is never processed twice, even if the workflow re-runs. | Must |
| R5 | Existing companies and contacts are matched, not duplicated. New ones are created. | Must |
| R6 | Each request is assigned using the Routing Rules table in Airtable. If the owner is on leave, the backup is used. If no rule matches, it goes to the default owner. | Must |
| R7 | The team can change routing rules, team members and leave status in Airtable without code changes. | Must |
| R8 | Each request gets a draft reply in the client's language, following the reply tone guide. | Must |
| R9 | Draft replies state only facts found in the knowledge base. Missing facts appear as "[team to confirm]". | Must |
| R10 | Requests the system can't handle confidently are marked "Needs review" with a reason, never guessed. | Must |
| R11 | Spam, newsletters and out-of-office replies are marked "Not a request" and not assigned. | Should |
| R12 | Urgent requests trigger an alert to the owner. | Should |
| R13 | The team receives a daily summary: processed, assigned, flagged, errors. | Should |
| R14 | Any failure sends an error alert and is logged. Nothing fails silently. | Must |
| R15 | Team members can ask a chat assistant questions such as "What's open for Omar?" and get answers from Airtable. The assistant cannot change data. | Could |

## 6. Quality requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| Q1 | **Timeliness:** a request appears in Airtable within 15 minutes of arriving. | Must |
| Q2 | **Reliability:** the system runs on a cloud server, independent of any personal laptop. | Must |
| Q3 | **Consistency:** the same request produces the same category, urgency and owner across repeated runs. | Must |
| Q4 | **Security:** API keys and passwords are never stored in code or documents. Each key has only the permissions it needs. | Must |
| Q5 | **Recovery:** if an outside service (OpenAI, Airtable, Gmail) is down, requests are processed on the next successful run. | Must |
| Q6 | **Cost:** the running cost per request is measured and documented. | Should |
| Q7 | **Maintainability:** the team can understand and operate the system using the handover docs, without the developer. | Must |

## 7. Acceptance criteria

The build is accepted when it passes these tests, run on a set of test requests with known correct answers. Twenty test requests are held back and used only for the final run.

| ID | Test | Pass if |
| --- | --- | --- |
| A1 | Category accuracy | At least 90% of test requests get the correct category |
| A2 | Assignment accuracy | At least 90% are assigned to the correct person |
| A3 | Urgent requests caught | At least 95% of truly urgent requests are marked Urgent |
| A4 | Consistency | Running the full test set 5 times gives identical category, urgency and owner for at least 95% of requests |
| A5 | No silent failures | 100% of test requests end up either assigned or flagged |
| A6 | Grounding | 0 draft replies contain a price, time or policy not found in the knowledge base |
| A7 | Unanswerable questions | 100% of questions the knowledge base can't answer are flagged, not answered |
| A8 | Duplicates | Re-running on already-processed requests creates 0 new records |
| A9 | Timeliness | A live test email appears in Airtable within 15 minutes |
| A10 | Handover | A person who didn't build it can change a routing rule using only the docs |

Each requirement is linked to its test in the final test report.

## 8. Assumptions

- Brightline will provide (or approve) the knowledge base content: services, prices, policies.
- Request volume stays under about 100 a day.
- Airtable, OpenAI, Supabase and Gmail accounts are owned by Brightline.
- Replies are written in English, Arabic or French.

## 9. Open questions for the client

1. Should urgent alerts go by email, SMS or a chat app?
2. Who reviews flagged requests when Maya is away?
3. How long should request records be kept?
4. Can client messages be sent to OpenAI for processing, or are there confidentiality limits?
5. Is there a monthly budget limit for running costs?

## 10. Sign-off

| Name | Role | Decision | Date |
| --- | --- | --- | --- |
| Maya | Account manager | | |
