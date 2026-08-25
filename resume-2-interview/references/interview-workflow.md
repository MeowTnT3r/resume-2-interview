# Interview Workflow Reference

Loaded by `SKILL.md` once active claim cards exist. Governs phase-two interview-report research, source records, the three-class question taxonomy, deduplication, technology indexing, concise core answers, and on-demand detailed expansions.

This file is a reference, not a user-facing surface. Follow `SKILL.md` for boundaries, read-only repository handling, output-directory rules, and the three-artifact contract.

## When this reference applies

Load this file only when at least one active claim card exists in `PROJECT_RESUME.md` and the user is asking for one of:

- real interview report collection (phase two);
- building or refreshing the three-class question map;
- concise core answers or on-demand detailed expansions;
- source-record refresh, archival, or restoration;
- claim-level research updates after an edit, snapshot change, or assumption correction.

Do not load this file for the initial repository-only walk that `SKILL.md` already covers. Do not restart the full workflow when a targeted update can establish the result.

## Phase-two source collection

Phase two runs after `PROJECT_RESUME.md` contains active claim cards. It is distinct from phase-one market-language research, which runs before tailored drafting and must not collect or label real interview questions.

### Inputs to phase two

- The active claim cards from `PROJECT_RESUME.md`, especially `Claim ID`, `Technologies`, `Features`, `Implementation flow`, `Internals`, and `Implied contribution`.
- The recorded target-job context: role name, complete job description when supplied, and the visible assumptions from `Tailoring context and phase-one research`.
- The user's conversational language, since the interview guide follows that language by default.
- The repository snapshot from `PROJECT_FACTS.md`, so source collection can note when evidence is being refreshed.

### Query matrix

Build every phase-two query from a combination of these dimensions. A single dimension alone (for example, a bare technology keyword) is not a sufficient query.

- `Recruiting market`: the market recorded in tailoring context, or `Unspecified` when only a role or JD was supplied.
- `Role synonyms`: the supplied or inferred role plus common synonyms and adjacent role names visible in phase-one research.
- `Experience level`: seniority from tailoring context; otherwise `Unspecified`.
- `Company context`: company type or industry from tailoring context; otherwise `Unspecified`.
- `Technologies`: only verified technologies attached to active claims, plus technologies named in a supplied JD as gaps to probe.
- `Concrete claim mechanisms`: the specific boundary, validation path, state transition, algorithm, or failure behavior named in each active claim card. Use the claim's `Features` and `Internals` wording, not generic project praise.
- `Interview-intent terms`: terms that signal interview reports rather than documentation, for example `interview`, `面试`, `面经`, `phone screen`, `onsite`, `panel`, `question asked`, `经验`, `实录`.
- `Relevant languages`: the user's conversational language plus the JD language when one was supplied.

Combine dimensions into concrete queries. Example shape: `<role synonym> <experience level> <company context> <technology> <claim mechanism> <interview-intent term>`. Drop a dimension only when it is `Unspecified` and no assumption can fill it; record which dimensions were dropped.

### Freshness window

- Default preference: sources published within the most recent three years relative to the analysis timestamp.
- Enduring fundamentals exception: older sources remain eligible for timeless technical concepts (data structures, algorithms, language semantics, protocol fundamentals). When an older source is retained, keep its publication date visible and label the basis for the exception.
- Never backfill a missing publication date. An undated source is a clue, not a verified report.
- Record the access date for every retained source.

### Source record schema

Write one complete `### Source record: <stable-source-id>` subsection under a `## Interview source records` heading in `INTERVIEW_GUIDE.md` for every retained source. Use a stable lowercase kebab-case identifier derived from the source's title, author, or platform — never from the order of collection, the access date, or a row number.

Every source record must use these exact field labels, in this order, with a meaningful value on the same line. Use an explicit `Unknown` value for a field whose information is genuinely unavailable; never invent a value.

1. `Source ID:` — the stable identifier, repeated.
2. `Direct link:` — the canonical URL; `Unknown` only when no traceable link exists, in which case the source is a clue and cannot support a real interview label.
3. `Title:` — the source's own title.
4. `Author or platform:` — author, site, or platform name.
5. `Publication date:` — ISO 8601 date when available; `Unknown` for undated material.
6. `Access date:` — ISO 8601 date of retrieval.
7. `Company:` — the company the report names; `Unknown` when not stated.
8. `Role:` — the role the report concerns; `Unknown` when not stated.
9. `Experience level:` — level when stated; otherwise `Unknown`.
10. `Tags:` — concise technology and topic tags drawn from the report.
11. `Original question wording:` — verbatim short wording(s) drawn from the report when present; `None quoted` when the report summarizes without quoting.
12. `Summary:` — a short summary in the user's conversational language; never a copy of the full page.
13. `Quality tier:` — one of the tier labels below.
14. `Independent origin:` — `Yes` for the origin source, `No — repost of <source-id>` for a duplicate of an already-recorded origin.
15. `Provenance:` — `Interview report` for sourced material; `Clue or signal` for untraceable or undated material that cannot support a real interview label.

### Source quality tiers

Rank by traceability and context, not by a fixed host whitelist. A well-known domain never automatically proves quality; an unfamiliar domain with a traceable first-person report ranks above an anonymous compilation.

- `Tier A — traceable first-person report`: a direct link, a named author or accountable platform, a publication date, and a first-person account of an interview at a named company for a named role.
- `Tier B — sourced compilation`: a direct link and publication date, but secondary aggregation or summarization without a single first-person account.
- `Tier C — undated or untraceable`: no publication date, no direct link, or no accountable author. Cannot alone prove a company asked a question; remains a clue.
- `Tier D — assembled or syndicated`: obvious content-farm patterns, untraceable copied text, or undated reposts. Down-rank to clue status and never count as an independent occurrence.

### Down-ranking and independence

- Undated reposts, untraceable collections, obvious content farms, and assembled material are down-ranked to `Tier C` or `Tier D` and cannot alone prove that a company asked a question.
- A repost of an already-recorded origin source does not increase the independent-source count. Record it with `Independent origin: No — repost of <source-id>` and keep it linked to the origin, not as a new source.
- Frequency language such as `commonly asked`, `frequently appears`, or `multi-source` is allowed only when at least two independent origins support the same canonical question. A single source syndicated across multiple reposts never produces frequency language.
- Search-result counts, repost counts, and model intuition never count as interview-frequency evidence.

### Storage rules

- Store only summaries and the short verbatim question wording needed to support the question map. Never copy a complete external page into an artifact.
- Keep the canonical URL rather than a saved page body. When a source disappears later, keep the recorded metadata and mark `Direct link: Unknown — previously <url>` only when the link has been observed to degrade.
- Summaries use the user's conversational language. Question wording preserved verbatim stays in the source's original language.

### Controlled and live research

- When the user supplies a controlled result set as authoritative input, treat it as the complete phase-two result. Do not browse the web and do not add live results. Preserve every supplied record and every supplied field semantically, including tags, original wording, independence, and governance notes; do not summarize away a field that determines whether a source supports a canonical question.
- Before drafting frequency language, build a support table with one row per canonical question and the exact `Source ID` values of its supporting independent origins. Count only records marked `Independent origin: Yes`. If the count is below two, frequency language is forbidden. If controlled-input governance states that a question has two independent origins, verify that both resulting source records still contain the relevant tag, wording, or summary connection before drafting the question map; otherwise repair the record mapping rather than discarding the supplied relationship.
- When web research is available, use the query matrix above. When web research is unavailable, proceed with job-derived and project-deep-dive questions and explicitly report that real-interview evidence is unavailable for the current run (see `references/optional-work.md` and the degradation rules in `SKILL.md`).
- Never fabricate source metadata, publication dates, company attribution, or frequency during degradation.

### Phase-two completion

Before phase two closes, audit the source records:

- every retained source has a stable `Source ID` and a `### Source record:` subsection;
- every field is present with a meaningful value or an explicit `Unknown`;
- `Quality tier` is one of the four labels;
- `Independent origin` correctly distinguishes origins from reposts;
- `Provenance` is `Interview report` only for traceable sourced material;
- no undated or untraceable source is labeled `Interview report`;
- frequency language appears only where independent origins support it;
- every frequency claim can be recomputed from the support table and names at least two distinct `Source ID` records whose `Independent origin` is `Yes`;
- no complete external page is copied into an artifact.

State in the interview guide that phase two completed and name the number of independent origins retained.

## Three-class question taxonomy

Loaded for ticket 06. Governs the question map that lives in `INTERVIEW_GUIDE.md` once phase-two source records exist or the decision to degrade has been recorded.

### Question identifiers

Every active question receives a stable lowercase kebab-case identifier. Use the shape `q-<claim-key>-<mechanism-or-topic>` for project-deep-dive and job-derived questions, and `q-real-<claim-key>-<mechanism-or-topic>` for real interview questions. Identifiers must be deterministic from the claim and topic, not from statement order, the source row, or a timestamp.

### Question classes

A question is labeled with exactly one of these classes. The label is user-visible.

- `Real interview question`: requires at least one qualifying `Interview report` source record. Display the company, role, publication date, and direct link for every supporting source. Never apply this label to a model-generated question or to a question supported only by a `Tier C` or `Tier D` clue.
- `Job-derived question`: derived from a supplied JD or recorded market priority. Point to the requirement that caused the inference using a `Requirement provenance:` field that matches the tailoring-context record. Never present this as a real interview report.
- `Project-deep-dive question`: derived from an active claim and repository evidence. Point to the `Claim ID` and the supporting repository evidence path. Never present this as a real interview report.

### Canonical questions and deduplication

- Normalize similar questions into one canonical question while preserving every original wording and every direct source link.
- A canonical question record lists every supporting source by `Source ID` and keeps the original wording(s) verbatim in an `Original wording:` field.
- Reposts of the same origin do not increase the independent-source count.
- Frequency language (`multi-source`, `commonly asked`, `frequently reported`) is allowed only when at least two independent origins support the same canonical question.

### Organization

- Primary structure is by claim. Under each claim, group its real, job-derived, and project-deep-dive questions.
- Secondary structure is a `## Technology index` that lists every technology tag and the question identifiers that reference it.
- Company, role, publication date, and source are filters expressed as metadata on each question, never as the primary document structure.

### Question map audit

Before the question map is considered complete, audit:

- every active question has a unique stable identifier and exactly one class label;
- every `Real interview question` has at least one `Interview report` source;
- every `Job-derived question` points to a recorded requirement;
- every `Project-deep-dive question` points to an active claim and repository evidence;
- deduplication preserved original wording and source links;
- frequency language appears only where independent origins support it;
- archived questions do not appear in active priorities or the technology index.

## Core answers and on-demand deep dives

Loaded for ticket 07. Governs concise initial answers and later targeted expansions.

### Concise core answers

For each core question, the initial `INTERVIEW_GUIDE.md` entry contains:

- `Question ID:` — the stable identifier.
- `Question class:` — the taxonomy label.
- `Resume basis:` — the claim identifier and a short restatement when the question touches a claim.
- `30-second answer:` — a brief spoken answer.
- `Key points:` — three to five concise points.
- `Project code entry:` — the repository path and symbol to open first.
- `Expansion directions:` — explicit directions available for deeper exploration, naming implementation, rationale, internals, trade-offs, follow-ups, and evidence.

The initial guide must not eagerly generate full essays for every possible question. Keep the concise shape unless the user requests an expansion.

### On-demand detailed expansions

Generate a detailed expansion only when the user requests one by question or claim. A detailed expansion covers, in this order:

1. `Direct answer:` — the technical answer.
2. `Interview phrasing:` — a concise spoken version.
3. `Project implementation:` — repository-specific implementation, cited to repository evidence.
4. `Selection rationale:` — why this approach was chosen, evidence-aware; do not invent a design decision.
5. `Internals or algorithm:` — boundary, data structure, algorithm, or runtime behavior; otherwise state what remains unknown.
6. `Trade-offs:` — evidence-aware benefits and limitations.
7. `Likely follow-ups:` — adjacent questions the interviewer may ask.
8. `Evidence:` — repository evidence for project behavior, primary technical sources for general behavior, and interview-report sources for interview-occurrence claims.

Missing evidence remains visible. Do not fill gaps with invented implementation details.

### Provenance by answer type

- Project implementation claims cite repository evidence paths.
- General technical behavior cites official documentation, standards, or original papers when available; do not misuse implementation evidence as universal theory.
- Claims about what interviewers asked cite interview-report sources; model-generated questions never appear as real interview history.

### Advisory boundary

Advice may identify expression structure, likely follow-ups, confusing concepts, and optional next actions. It must not score mastery, readiness, or pass probability, and it must not block the user's chosen resume wording.

## Source refresh and archival

- When a source degrades or disappears, keep the recorded metadata and mark the direct link as observed-degraded. Do not delete the source record; archived sources remain restorable.
- When claims are archived, their linked questions, answers, and source relationships move into an archive section under `## Archived interview research` and are excluded from active priorities and the technology index. See `references/incremental-updates.md` for the managed-object contract.
- Restoring a claim restores its linked research with stable identifiers and provenance intact.
