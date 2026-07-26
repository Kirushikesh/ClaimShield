# ClaimShield

A pre-submission health-insurance claim auditor. Upload a photographed hospital discharge summary + itemised bills, your policy document, and the insurer's claim form — ClaimShield reads all three with Sarvam's Document Intelligence (Digitise) + Sarvam-30B, tells you exactly which claim-form fields are filled, missing, or illegible, audits the claim against your policy's actual clauses (room-rent cap, initial waiting period), and gives you a filled-in claim form ready to submit.

It refuses to guess anything it can't read — an illegible field is flagged for the hospital/doctor to clarify, not silently filled in with a plausible-sounding value.

**Live demo:** https://pure-abundance-production-0330.up.railway.app/

Built for the Sarvam Epoch Buildathon. See [resources/IDEA_SCOPE.md](resources/IDEA_SCOPE.md) for the full product scope and rationale.

## How it works

1. **Claim-form-driven extraction** — the claim form you upload is read once to derive the actual fields it asks for (patient identity, hospitalisation details, claimed amounts). There's no hardcoded field list; a different insurer's form yields a different field schema automatically.
2. **Document extraction** — each uploaded document (bills, discharge summary, ER record, receipts) is OCR'd via Sarvam Digitise, then Sarvam-30B extracts the claim-form fields from it, refusing any field it can't read clearly rather than guessing. Each document is also classified as a `bill`, `receipt`, or `other`.
3. **Merge** — for identity-like fields (patient name, hospital, diagnosis, …) the highest-confidence value across documents wins. For the bill total, every document classified as a `bill` is summed (a real hospitalisation is usually billed across several separate bills — room, pharmacy, lab, misc.); `receipt` documents are excluded from the sum since they aggregate the other bills' amounts already.
4. **Policy audit** — the policy document is chunked and indexed with a runtime BM25 index (no fixed keyword list), then queried for the room-rent, proportionate-deduction, and initial-waiting-period clauses. Every quoted clause is verified as a literal substring of the source text before it's trusted; anything that doesn't ground is dropped and reported as "insufficient data" instead of asserted.
5. **Rejection-risk report** — deterministic rules (room-rent cap math, waiting-period day-gap check) run against the extracted fields and the verified policy clauses, citing the exact clause and source line behind each finding.
6. **Filled claim form** — the merged field values are written back into the original claim-form PDF for download, plus a step-by-step guide (localised) on submitting it through the insurer's own portal.

## Stack

- **Backend:** Python 3.12, FastAPI, [Sarvam AI SDK](https://docs.sarvam.ai) (Document Intelligence + `sarvam-30b` chat), `rank-bm25` for local lexical retrieval, `pypdf` for born-digital PDF text, `reportlab`/pdf-fill for the output form.
- **Frontend:** React 19 + Vite, no UI framework — hand-styled.
- **Package management:** [`uv`](https://docs.astral.sh/uv/) for Python, `npm` for the frontend.

## Repository layout

```
backend/
  app/
    main.py                 FastAPI app + /api routes
    sarvam_client.py         Digitise + Sarvam-30B extraction pipeline
    claim_form_extractor.py  Derives the field schema from the uploaded claim form
    doc_text.py              pypdf (PDF) / Digitise (image) text extraction
    rag.py                   Runtime BM25 chunk index over the policy document
    policy_extractor.py      Policy clause extraction + grounding verification
    merge.py                 Per-document field merge + bill-total summation
    rules_engine.py          Room-rent / waiting-period audit + totals
    fill_claim_form.py       Writes merged fields back into the claim-form PDF
    schema.py                Pydantic models shared across the pipeline
    policies/                Reference policy rule sheets (fallback data)
frontend/
  src/
    App.jsx                  Upload flow, checklist, findings report, chat
    catalog.js                Static insurer / policy-type demo catalog
    i18n.js                   UI string translations (en/hi/ta/te/bn/mr)
    submissionSteps.js         Insurer-portal submission steps per language
resources/
  IDEA_SCOPE.md              Product scope, rubric strategy, milestones
  test_docs/                 Sample claim documents used for manual testing
```

## Running locally

### Prerequisites

- Python 3.12+, [`uv`](https://docs.astral.sh/uv/)
- Node 18+, `npm`
- A Sarvam AI API key ([docs.sarvam.ai](https://docs.sarvam.ai))

### Backend

```bash
cd backend
echo "SARVAM_API_KEY=sk_..." > .env   # or set it in the repo-root .env
uv sync
uv run uvicorn app.main:app --reload --port 8010
```

The API listens on `http://localhost:8010`. Health check: `GET /health`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Opens on `http://localhost:5173`, proxying `/api` to `http://localhost:8010` (see `vite.config.js`). Override the backend URL with `VITE_API_URL` in `frontend/.env` if needed.

## API

| Method & path | Purpose |
|---|---|
| `GET /health` | Liveness check |
| `POST /api/audit` | Main pipeline: `files[]` (claim docs), `policy_file`, `claim_form` → field checklist + rejection-risk report |
| `POST /api/extract` | Single-file debug extraction against a fixed field list |
| `POST /api/chat` | Conversational assistant over a completed audit's fields/findings |
| `POST /api/fill-claim-form` | Fills the original claim-form PDF with merged field values, returns it for download |

## Design principles

- **Refuse rather than guess.** Every extracted field carries a `filled` / `missing` / `illegible` status; nothing is inferred from general knowledge if it isn't literally present and legible in a source document.
- **Grounded clauses only.** Policy clause quotes are verified as exact substrings of the digitised source text before use; ungrounded claims are dropped, not surfaced.
- **No hardcoded field lists.** The claim-form schema and the audit's field aliases are derived from whatever form is actually uploaded, so a different insurer's form works without code changes.
