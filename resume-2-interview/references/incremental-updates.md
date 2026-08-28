# Incremental Updates Reference

Loaded by `SKILL.md` when the user edits, removes, restores, or refreshes a claim; when the repository snapshot changes; or when recruiting assumptions or language preferences change. Governs managed-object stability, targeted dependency updates, archival, restoration, and snapshot refresh.

This file is a reference, not a user-facing surface. Follow `SKILL.md` for boundaries, read-only repository handling, output-directory rules, and the three-artifact contract.

## When this reference applies

Load this file only when at least one active claim card exists in `PROJECT_RESUME.md` and the user is asking for one of:

- editing an existing resume statement in natural language;
- removing a claim and archiving its linked research;
- restoring an archived claim;
- refreshing facts and claims after a repository snapshot change;
- correcting a recorded recruiting assumption or language preference.

Do not load this file for the initial repository-only walk that `SKILL.md` already covers. Do not restart the full workflow when a targeted update can establish the result.

## Managed-object contract

### Stable identifiers

- `PROJECT_FACTS.md`, `PROJECT_RESUME.md`, and `INTERVIEW_GUIDE.md` are managed documents. Every managed object inside them has a stable identifier that survives edits.
- Claim identifiers (`claim-<feature-key>`) are deterministic from the durable feature or mechanism, never from statement order, prose, timestamps, or the user type.
- Question identifiers (`q-...`, `q-real-...`) are deterministic from the claim and topic.
- Source identifiers (`<stable-source-id>`) are deterministic from the source's title, author, or platform.
- Reuse an existing identifier for the same underlying claim even when the wording changes. Create a new identifier only when the user explicitly creates a distinct new claim.

### Update boundary

- A targeted update loads only the existing three artifacts and the referenced repository areas, claims, questions, and sources needed by the request.
- Preserve unaffected managed objects and user-authored content byte-for-byte where the document contract permits.
- User notes, custom prose, and unmanaged sections survive regeneration.
- Do not restart the full workflow when a targeted update can establish the result.

## Incremental claim editing

### Identifying the target claim

The user can identify a claim by:

- the stable claim identifier;
- the active statement wording;
- an unambiguous conversational reference (for example, "the validation claim" when only one claim concerns validation).

When the reference is ambiguous, ask the user to disambiguate before editing. Never silently choose one claim over another.

### Applying an edit

- User-supplied resume text becomes the active wording and is not silently replaced by a generated alternative.
- The claim identifier survives a wording edit unless the user explicitly creates a distinct new claim.
- Increment `Statement version:` inside the claim card when the active statement wording changes. Keep prior wording in `Change history:` with the analysis date.
- New technologies or mechanisms introduced by the edit trigger targeted evidence and question updates; inspect repository evidence for the new mechanism before raising its evidence state.
- Removed mechanisms are removed from the active claim dependencies without deleting unrelated research.
- Only the affected claim card, evidence links, questions, answers, and indexes change.
- Conflicts between the edited wording and available evidence are reported without blocking the user's text.

### Preservation guarantees

- User notes (`User notes:`) are preserved verbatim where practical.
- User-authored resume text wins over generated prose; the skill never silently replaces user text.
- Unrelated claim cards, questions, source records, and answers remain unchanged.
- User-authored sections outside managed objects survive byte-for-byte where the document contract permits.

## Claim archival and restoration

### Removing an active claim

- Removing an active claim moves the claim and its linked questions, expanded answers, and source relationships into a `## Archived claim research` section (in `PROJECT_RESUME.md` for claim cards; in `INTERVIEW_GUIDE.md` for linked questions, answers, and source relationships).
- Archived content is excluded from the current resume, active question priorities, and the active technology index.
- The active statement is removed from the generic project entry and from any job-specific variant. If the active statement count drops below three and evidence still supports three distinct statements, surface that gap; do not silently fabricate a new claim.
- Archived content retains its stable identifiers, provenance, and change history.

### Restoring an archived claim

- Restoring a claim moves its research back from the archive into the active sections.
- Stable identifiers are preserved across archival and restoration.
- The restored claim re-enters active priorities and the technology index only after its repository evidence is reconfirmed; if the repository changed, run the snapshot-refresh check first.

### Archive audit

Before archival or restoration is considered complete, audit:

- archived identifiers do not appear in active priorities, the active question map, or the active technology index;
- restored identifiers reappear with their original provenance and stable identifiers intact;
- unrelated claims and research are unchanged.

## Repository snapshot refresh

### Detecting a snapshot change

- The repository snapshot recorded in `PROJECT_FACTS.md` includes repository identity, branch, commit, dirty-worktree state, and analysis timestamp.
- A refresh compares the current repository state to the recorded snapshot. A changed branch, commit, or dirty-worktree state is detected against the recorded project snapshot.
- When Git metadata is unavailable, compare the file-content hash manifest recomputed at refresh time against the manifest recorded at analysis time.

### Identifying stale material

- Repository changes identify potentially stale facts and claims before replacing any user-authored content.
- A fact is stale when its evidence path changed or its verified result no longer holds.
- A claim is stale when its `Evidence` references changed, its `Implementation flow` no longer matches the inspected source, or its `Internals` no longer hold.
- Stale facts and claims are marked with a `Stale — refresh pending` label inside their records; user-authored wording is never silently replaced.

### Targeted refresh

- Refresh analysis is limited to project areas and managed objects affected by the detected change when that boundary can be established.
- Unchanged user notes and unrelated claims remain intact during refresh.
- After refresh, re-audit cross-artifact integrity: each active resume claim has exactly one active card; each active project question names an active claim and repository evidence; archived identifiers do not appear in active priorities or indexes; every `Real interview question` has a qualifying source record.

## Assumption and language correction

### Correcting a recruiting assumption

- Every inferred default that materially affects research or wording is visible and distinguishable from user-provided context in `Tailoring context and phase-one research`.
- The user can correct an assumption conversationally. A correction triggers only the affected research, variant, and question updates.
- When a corrected assumption changes phase-one market terminology, re-run phase one only for the affected dimensions and update `Tailoring context and phase-one research` records.
- When a corrected assumption changes phase-two query dimensions, re-run phase two only for the affected queries and update source records; do not discard retained sources unless they no longer match the corrected targeting.

### Changing language

- All model-authored artifact content follows the user's language inferred from their latest direct request and conversation, including resume text, headings, labels, project explanations, questions, and interview-guide prose.
- Repository content, a JD, a role name, or an external source written in another language does not change the output language. Keep only precision-sensitive proper nouns, technology names, code identifiers, paths, URLs, citations, and stable IDs in their original form.
- An explicit user language request overrides inference. Produce bilingual or mixed-language content only when the user explicitly requests it, without duplicating unrelated content.
- A language change rewords existing managed content; it does not restart the workflow or alter stable identifiers, evidence states, or provenance.

## Advisory boundary

Incremental updates remain advisory. Explain evidence gaps, conflicts, expression risks, likely follow-ups, and optional next actions without mastery scores, readiness gates, pass-probability estimates, mandatory quizzes, or blocking the user's chosen resume wording.
