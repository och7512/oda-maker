# Asia Two-Country Technical Proposal Completion Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce a submission-ready, approximately 50-page technical proposal for the KOFIH mid-term evaluation RFP.

**Architecture:** Build one source document containing the RFP-aligned body and appendices, then export a Korean-font PDF as the visually verified distribution artifact. The editable DOCX is generated from the same controlled source, while factual uncertainty is isolated in an evidence-verification appendix rather than invented.

**Tech Stack:** Python 3.12, python-docx, ReportLab, pypdf, Poppler.

## Global Constraints

- Use the RFP as the controlling source for procurement requirements and current scope.
- Treat the Cambodia formative and initial-design reports as design/baseline evidence, not proof of current implementation results.
- Keep 7 RFP-designated EmONC facilities analytically separate from the earlier 42-facility design universe.
- Do not include a price proposal, unverified personal credentials, or unconfirmed emergency-medicine faculty details.
- Use Korean-capable embedded AppleGothic for the final PDF and visually inspect all pages.

---

### Task 1: Build the full technical proposal source

**Files:**
- Create: `tmp/build_full_technical_proposal.py`
- Create: `deliverables/asia-two-country-technical-proposal-complete.docx`

- [ ] Draft the RFP-aligned cover, executive summary, proposal body, implementation schedule, management plan, capability statement, and appendices.
- [ ] Include country-specific evaluation methods and Cambodia evidence safeguards.
- [ ] Generate an editable DOCX with explicit proposal typography, heading hierarchy, table geometry, page numbering, and appendices.

### Task 2: Produce and verify the submission PDF

**Files:**
- Create: `deliverables/asia-two-country-technical-proposal-complete.pdf`
- Create: `tmp/pdfs/final-proposal/`

- [ ] Build a PDF from the same proposal source using an embedded Korean font.
- [ ] Render every PDF page to PNG and inspect a contact sheet plus representative dense pages.
- [ ] Verify title, RFP scope, planned personnel, Cambodia facility guardrails, and page count using extracted PDF text.

### Task 3: Finalize accompanying evidence material

**Files:**
- Modify: `deliverables/cambodia-reference-update-note.md`

- [ ] Add the final proposal cross-reference and a concise list of facts requiring confirmation at inception.
- [ ] Verify that the evidence note and proposal use the same 7-facility / 42-facility distinction.
