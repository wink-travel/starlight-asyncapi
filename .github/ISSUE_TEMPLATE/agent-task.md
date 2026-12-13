---
name: Task (agent-friendly)
about: A single, well-specified change that a human or an automation agent can pick up without guessing
title: "<type>(<scope>): <one-line summary>"
labels: []
---

<!--
One concern per issue. Epics and audits get declined by automation.
Add the `agent-ready` label only once every section below is filled in, and never together with `Needs triage`.
This repo's constraints are listed below; an agent will follow them, so please read them too.
-->

**Where:** File path(s) or module, e.g. `src/...`

**Problem / goal:**
What is wrong, missing or wanted, and why. Quote the current text, error or behaviour.

**Change wanted:**
The specific outcome. If there are two reasonable interpretations, say which one you mean.

**Source of truth:**
The AsyncAPI 3.x specification and the example schemas in `schemas/`.
<!-- Required for anything about product behaviour, pricing, availability, legal terms or API contracts. Link the spec, schema, doc or file. -->

**Done when:**
- [ ] <specific, checkable outcome>
- [ ] No unrelated files changed

**Stack:** TypeScript, pnpm workspace (`packages/`), Changesets, Astro Starlight plugin for AsyncAPI 3.x.

**Verify with:**
- `pnpm install`, then lint, type-check and tests from the workspace root (see package.json)

**Constraints for this repository:**
- A user-visible change needs a Changeset (`.changeset/`).
- This is the AsyncAPI analogue of `starlight-openapi`: keep behaviour and options consistent with it.
- Do not run release scripts, tag, publish or deploy. Releases are cut by a human.

**Out of scope:** hosting, deploy, CI and release configuration, and anything the constraints above rule out.
