# Optional Work Reference

Loaded by `SKILL.md` only when the user asks for a presentation prompt, application checklist, project execution, testing, benchmarking, or source-code modification. Governs on-demand auxiliary materials and the explicit project-execution branch.

This file is a reference, not a user-facing surface. Follow `SKILL.md` for boundaries, output-directory rules, and the three-artifact contract. The normal repository-to-resume workflow remains read-only and does not enter this branch without an explicit mutation or execution request.

## When this reference applies

Load this file only when the user explicitly asks for one of:

- a presentation prompt derived from current project facts and claims;
- an application checklist derived from the current resume variant and evidence state;
- project execution (running, testing, or benchmarking the target project);
- project modification (implementing, refactoring, or improving the target project).

Auxiliary material is generated only after an explicit user request. An ordinary resume or interview workflow must not produce either auxiliary output.

## Auxiliary materials

### Presentation prompt

- Derived from active project facts, claims, evidence, and target-role context rather than a generic project template alone.
- Names the project identity, the verified mechanisms that anchor each active claim, and the target-role priorities recorded in tailoring context.
- Suggests a spoken narrative structure tied to claim evidence; does not invent a result, metric, or business effect the repository does not support.
- Generated as a transient response or an on-demand file in the output directory; never a fourth durable core artifact.

### Application checklist

- References the current resume variant, claim evidence states, and source availability.
- Records which claims are `Verified repository behavior`, `Partially verified`, or `Unverified` and which sources support real-interview questions.
- Notes where evidence gaps, unsupported technologies, or missing metrics could attract follow-up questions.
- Declares readiness information (what is evidenced and what is not) without declaring the user ready or unready, and without a mastery score, readiness gate, pass prediction, or mandatory training step.

### Auxiliary boundary

- Auxiliary output does not create a fourth durable core artifact or alter the three-artifact contract.
- Generated material contains no mastery score, readiness gate, pass prediction, or mandatory training step.
- An ordinary workflow produces neither output; behavioral tests prove the absence of auxiliary output during the normal path.

## Explicit project execution and modification branch

### Branch entry

- The normal repository-to-resume workflow remains read-only and does not enter this branch without an explicit mutation or execution request.
- Entry requires an explicit user request to run, test, benchmark, or improve the target project. A request for resume or interview material never enters this branch.

### Constraint collection

- Explicit project work collects only relevant time, machine, Docker, database, GPU, remote-resource, and budget constraints.
- Constraints are recorded visibly; when a constraint is missing, state the conservative assumption or ask only for the missing constraint that blocks the chosen depth.

### Depth choices

The branch supports these depth choices without making any depth mandatory for resume generation:

- `Interview-only`: read and explain; no execution, no mutation. Used when the user wants preparation material only.
- `Smoke-test`: run a single lightweight check (for example, the existing test command) to confirm the project behaves as the facts state.
- `Local-full-run`: run the full local test suite and any local benchmark the user requests.
- `Remote-full-run`: run or deploy to remote infrastructure the user identifies; collect only the resources the user names.

### Risk tiers for improvements

Suggested improvements are grouped into low-, medium-, and high-risk options with user-visible cost and verification expectations:

- `Low risk`: small, explainable change; covered by an existing test or a test the change itself adds; reversible locally.
- `Medium risk`: broader change touching more than one module; requires running the full local suite to verify; may need a new adapter or boundary.
- `High risk`: deeper exploration that may change the system boundary, public interface, or data shape; requires explicit user confirmation before starting and a full verification run after.

### Execution safety

- A selected implementation, test, benchmark, or run follows normal repository safety, dependency-check, and verification rules.
- External-tool commands are preceded by the required availability and version checks under the repository's PowerShell instructions.
- Before running an external executable, confirm it with `Get-Command <tool>`; before using Python or Node.js, confirm the installed command and version.
- Use `Start-Process -Verb RunAs` when elevation is required and the user consents.
- Use `.ps1` for generated PowerShell scripts; explain and use `Set-ExecutionPolicy RemoteSigned` first if execution policy must change.

### Snapshot refresh after project work

- After project work, snapshot refresh updates only affected facts, claims, questions, and metric evidence where possible.
- The refresh follows `references/incremental-updates.md` for stale marking, targeted refresh, and preservation of user-authored content.
- Metric evidence produced by a benchmark becomes `Measured` only when the repository contains the benchmark evidence; a user-reported benchmark remains user-attested.

### Context ceiling

- Any individual requested modification that cannot remain below the hard context ceiling is split into its own follow-on ticket rather than absorbed here.
- Treat each requested project change as a separately bounded coding task when its own scope would approach the context ceiling.

## Advisory boundary

Optional work remains advisory. Project execution and modification support the user's stated goal; they do not score mastery, enforce readiness gates, predict interview success, or block the user from using any resume wording. Presentation prompts and application checklists offer structure and evidence awareness without declaring readiness.
