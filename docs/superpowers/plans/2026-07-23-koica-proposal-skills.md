# KOICA Proposal Skills Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add two reusable KOICA proposal skills and one Papua UNICEF fact file to the project.

**Architecture:** Keep workflow instructions in individual `SKILL.md` files. Store all tender-specific, volatile details in a separately versioned Markdown fact file. Use a small shell-based content check for deterministic validation.

**Tech Stack:** Markdown, POSIX shell utilities.

## Global Constraints

- Use lowercase hyphenated skill names.
- Do not put Papua-specific facts in a skill body.
- Cite a source file and page/section for extracted or reviewed requirements.
- Never infer a missing procurement requirement.

---

### Task 1: Establish the Papua UNICEF fact file

**Files:**
- Create: `project-facts/papua-unicef-2026.md`

**Interfaces:**
- Produces: the authoritative project facts read by both skills.

- [ ] Write the fact file with its stable headings and known values.
- [ ] Include a distinct “Do not confuse” entry for the UNFPA midwifery tender.
- [ ] Confirm every volatile fact is located here rather than in either skill.

### Task 2: Create the RFP extraction skill

**Files:**
- Create: `skills/oda-rfp-extract/SKILL.md`

**Interfaces:**
- Consumes: a procurement notice, RFP, and a project fact file.
- Produces: an evidence table and a fact-file update proposal.

- [ ] Write a source-first extraction workflow with an evidence-table contract.
- [ ] Require explicit ambiguity and cross-document-conflict reporting.
- [ ] Include a compact example row and a final handoff format.

### Task 3: Create the compliance review skill

**Files:**
- Create: `skills/proposal-compliance-review/SKILL.md`

**Interfaces:**
- Consumes: an RFP evidence table, fact file, proposal files, presentation, and evidence attachments.
- Produces: a prioritized compliance register and release decision.

- [ ] Write a review workflow ordered by submission-invalidating risks.
- [ ] Require tender-identity checks to prevent cross-project contamination.
- [ ] Include finding severity definitions and an example finding.

### Task 4: Validate and revise

**Files:**
- Modify: all files created in Tasks 1–3 as needed.

**Interfaces:**
- Produces: validated Markdown skill folders and fact file.

- [ ] Run content checks for frontmatter, source rules, fact-file references, required headings, and the UNICEF/UNFPA separation.
- [ ] Run application prompts against each skill and correct any missing operational guidance.
