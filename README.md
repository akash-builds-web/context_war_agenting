# Context War — Campus Placement Eligibility Agent

An evidence-first agent for a fictional campus placement office. It receives a case ID, a question, and exactly 30 short records, then returns one of `eligible`, `ineligible`, or `insufficient_info` with at most five distinct evidence IDs.

## What is implemented

- `POST /api/context-war` accepts JSON `{ case_id, question, documents }`.
- Validates required case fields, exactly 30 documents, and unique non-empty document IDs.
- Applies explicit correction links (`replaces`, `supersedes`, or `corrects`) and ignores draft/unofficial material when a final/official record supersedes it.
- Evaluates supported structured facts and common text phrasing for CGPA, active backlogs, attendance, branch, graduation year, registration, and disciplinary clearance.
- Returns a minimal evidence list (up to five IDs) for the selected outcome.
- Browser UI supports loading an illustrative case, editing/importing/exporting the 30-record packet, submitting a question, and viewing the JSON result.
- `GET /api/health` is provided for deployment health checks.

## Inputs

Example request:

```json
{
  "case_id": "NEXA-DEMO-001",
  "question": "Does Asha qualify for the Nexa placement drive?",
  "documents": [
    {
      "id": "D1",
      "type": "final_policy",
      "authority": "official placement office",
      "status": "final",
      "facts": {"min_cgpa": 7.0, "max_active_backlogs": 0},
      "text": "Nexa final policy requires CGPA at least 7.0 and zero active backlogs."
    }
  ]
}
```

The example above is a single record excerpt; a valid API request must include **exactly 30** records with distinct IDs. Documents may include `id`, `type`, `authority`/`source`, `status`, `text`/`content`/`description`/`message`, `facts`, and correction references (`replaces`, `supersedes`, `corrects`).

Supported structured fact keys include: `min_cgpa`, `cgpa`, `max_active_backlogs`, `active_backlogs`, `min_attendance`, `attendance`, `allowed_branches`, `branch`, `allowed_batches`, `graduation_year`, `registration_required`, `registration`, `disciplinary_clear_required`, and `disciplinary_clear`.

## Output

Successful response:

```json
{
  "decision": "eligible",
  "evidence": ["D1", "D3", "D5"]
}
```

`decision` is one of `eligible`, `ineligible`, or `insufficient_info`. `evidence` contains one to five distinct IDs from the supplied packet. Invalid input returns HTTP 400 with an `error` message.

## Run locally

Requires Node.js 18+.

```bash
npm start
```

Open <http://localhost:3000>. Run automated tests with:

```bash
npm test
```

## Deploy on Render

1. Push this repository to a **public GitHub repository**.
2. In Render, choose **New + → Blueprint** and connect the public repository.
3. Render detects `render.yaml`; create the web service.
4. After deployment, open the generated `https://....onrender.com` URL. Check `/api/health` and submit a case in the UI.

## Reproducible Git history

Use a descriptive commit message such as:

```bash
git add .
git commit -m "Build Context War evidence-first placement eligibility agent"
git rev-parse HEAD
```

Record the full SHA printed by the last command in the hackathon submission form. The SHA is intentionally not fabricated here; it only exists after you create the commit in your Git repository.

## AI-use disclosure

See [`PROMPTS.md`](PROMPTS.md) for a transparent, redacted summary of the prompts and iteration steps used during development.

## Limitations and pre-built disclosure

- This is a deterministic, rule-based baseline; it does **not** call an external LLM or claim to be a trained model.
- The browser's preloaded sample packet is fictional demonstration data created for testing. It is not supplied by the hackathon and must not be represented as a real student record packet.
- The initial project scaffold, Node.js HTTP server, browser interface, rule-based decision logic, tests, and documentation were AI-assisted in this ChatGPT conversation and then assembled into this submission-ready repository.
- The implementation is not a guarantee of full hidden-test coverage. Expand and test the fact extractors, authority precedence, policy scope, and minimal evidence selection against the organizer's actual evaluation packet.
