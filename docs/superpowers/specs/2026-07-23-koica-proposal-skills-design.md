# KOICA Proposal Skills Design

## Goal

Create two reusable, project-local Codex skills for KOICA proposal work while keeping project-specific facts outside the skills.

## Structure

- `skills/oda-rfp-extract/`: extract verifiable requirements from ODA procurement notices and RFPs.
- `skills/proposal-compliance-review/`: compare proposal materials against those requirements before submission.
- `project-facts/papua-unicef-2026.md`: the single source of truth for this tender's changing facts.

## Rules

- Treat source documents as authoritative. Record source file and page/section; do not infer missing facts.
- Keep the skills reusable across KOICA tenders. Put tender-specific dates, budget, personnel, identifiers, and confusion risks only in a fact file.
- Escalate conflicts, missing evidence, and source ambiguity rather than resolving them silently.
- Classify review findings as `SUBMISSION-BLOCKER`, `REQUIRED-FIX`, or `IMPROVEMENT`.

## Papua Fact File

The fact file uses a stable schema for tender identity, schedule, contract, evaluation, submission, personnel, and document-confusion warnings. It records the UNICEF Papua tender separately from the UNFPA midwifery tender.

## Verification

Check both skills for required YAML frontmatter, searchable trigger descriptions, source-first rules, and the required fact-file path. Check the fact file for all schema headings and the UNICEF/UNFPA distinction.
