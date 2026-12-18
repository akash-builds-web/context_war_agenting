# AI Usage Log — Context War

This log summarizes the actual AI-assisted development conversation. It is a redacted, readable development log rather than a raw export. No credentials, private account data, or fabricated model/tool outputs are included.

## Prompt 1 — Understand the problem

**User request (paraphrased):** Explain the Context War placement eligibility problem: determine whether a student qualifies using 30 short records, respect final policies and official corrections, and cite at most five records.

**AI-assisted work:** Converted the statement into implementation requirements: three possible decisions, authority/supersession handling, minimal evidence, strict evidence-ID validation, and a `POST /api/context-war` contract.

## Prompt 2 — Build the project

**User request (paraphrased):** Build the complete solo hackathon project and implementation.

**AI-assisted work:** Created a Node.js HTTP API, browser-based interface, a deterministic evidence/rule engine, and a small automated test suite. The initial example used the Nexa policy, CGPA, and backlog records.

## Prompt 3 — Clarify missing input data

**User request (paraphrased):** Asked whether the records/data were supposed to be entered because the problem statement only contained the rules and demo case.

**AI-assisted revision:** Clarified that the organizer's actual 30-record packets were not included in the statement. Added fictional sample data only for local demonstration and kept the API able to accept a packet supplied at runtime.

## Prompt 4 — Improve UI/UX

**User request (paraphrased):** Improve the visual design and make the website work, while explaining why no real case data was supplied.

**AI-assisted revision:** Updated the browser UI with a dark dashboard style, record preview/editing, import/export, API status, decision output, and evidence display. The sample packet is labelled as illustrative rather than organizer-provided data.

## Prompt 5 — Prepare hackathon submission requirements

**User request (paraphrased):** Prepare the three submission requirements: public cloneable GitHub repository, live deployed URL, deployed commit SHA, documented inputs/outputs, pre-built disclosure, and an AI-usage log.

**AI-assisted revision:** Added this `PROMPTS.md`, expanded the README with request/response schemas and deployment steps, and added a Render Blueprint configuration. Publishing the repo and creating the live deployment still require the participant's GitHub and hosting account authorization.

## Iteration/testing record

- The demo response contract follows the required JSON shape: `decision` and `evidence`.
- The test suite covers the current baseline scenarios; run `npm test` before submission.
- The project is explicitly disclosed as a deterministic rule-based baseline, not an LLM-backed agent.
- Hidden test cases and the organizer's real 30-record packets were not available during this conversation. No claim is made that hidden tests have been passed.
