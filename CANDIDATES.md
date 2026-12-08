# Candidates — One-Shot TypeScript Prompt Formula

Judge brief (in order): sets the agent's role; spells out concrete engineering constraints (strict typing with no escape hatches, explicit error handling, tests, a clean build and lint gate); says how the agent verifies its own work and what proof it must show before calling the app shipped; stays adaptable across projects through placeholders, parameters or short variants. A senior staff engineer judge compares formulas two at a time and asks which one they would hand their own team before a sprint.

## All 6 candidates (char counts measured)

- V1 Checklist (343): ROLE: senior TypeScript engineer. CONSTRAINTS: strict mode, no any, no ts-ignore, zod at the boundary, explicit error handling, no console.log left behind. BUILD: scaffold src/tests/docs, implement features in order. No verification section at all: the agent decides for itself when it is done, which is exactly how zero-bug becomes three-bug.
- V2 Contract-first (319): Every function gets a contract first: input type, output type, error cases, all in zod schemas and TypeScript interfaces before a line of implementation. Implementation must satisfy the contracts; tests assert the contracts. Strong on types, silent on process: no build gate, no lint gate, no proof of anything running.
- V3 Test-first (336): Write the tests before the code: happy path plus three edge cases per feature, all failing first. Implement until green, then refactor. Typecheck, lint and build run after the tests pass. Disciplined, but the prompt never says what the app is for beyond the tests — a team handed this still has to guess the product from its test names.
- V4 Gate-driven (324): Four gates, nothing else: typecheck zero errors, lint zero warnings, tests all pass, build from a clean checkout. Paste the last 10 lines of each command. No role, no constraints, no structure: the gates catch failures but the prompt never prevents the sloppy code that fails them, so the agent burns its one pass on rework.
- V5 Placeholder template (348): A template made of placeholders: [APP], [VERSION], [FRAMEWORK], [STRUCTURE], [FEATURES], [ALLOW-LIST], [EDGE CASES]. Adaptable to any project by filling the brackets. But the brackets carry no guidance: a junior pasting it in fills [FEATURES] with a wish list and [EDGE CASES] with nothing, and the agent ships exactly what was asked — a wish list.
- V6 Sprint-ready (432): ROLE senior engineer; CONSTRAINTS strict mode, no any/ts-ignore/as-unknown-as, zod at the boundary, explicit errors, no console.log, allow-listed deps only; BUILD scaffolded structure, features in order, modules under 200 lines, no global mutable state; VERIFY four gates with pasted proof. Adapts through [BRACKETS] but has no closing proof of shipped and no variants: the last mile — what 'done' looks like — is left to the agent.

## Pick: V6, revised once

Pick rationale, judged against the brief in order: V6 is the only candidate that covers every clause of the brief — role, concrete constraints, verification with proof, and adaptability through brackets — in one pasteable text. V1 has no verification; V2 has no process; V3 never states the product; V4 prevents nothing, it only catches; V5 adapts but guides nothing. V6's gap was the closing mile: what 'shipped' means and how the formula scales down and up.

v1 (V6 as drafted):
ROLE senior engineer; CONSTRAINTS strict mode, no any/ts-ignore/as-unknown-as, zod at the boundary, explicit errors, no console.log, allow-listed deps only; BUILD scaffolded structure, features in order, modules under 200 lines, no global mutable state; VERIFY four gates with pasted proof. Adapts through [BRACKETS] but has no closing proof of shipped and no variants: the last mile — what 'done' looks like — is left to the agent.

v2 (final, 1361 chars):
ONE-SHOT TYPESCRIPT PROMPT FORMULA — paste to your coding agent, fill the [BRACKETS], ship in one pass.

ROLE: You are a senior TypeScript engineer shipping production code. Build [APP: what it does, who uses it, the one happy path] in TypeScript [VERSION] with [FRAMEWORK].

CONSTRAINTS (non-negotiable): strict mode on; no `any`, no `// @ts-ignore`, no `as unknown as` escapes; every external input validated at the boundary with zod; every error handled explicitly — no silent catches, no empty catch blocks; no `console.log` left in shipped code; dependencies only from [ALLOW-LIST], nothing new without asking.

BUILD: scaffold [STRUCTURE: src/, tests/, docs/]; implement [FEATURES, in order]; each module under 200 lines; pure functions where possible; no global mutable state.

VERIFY (before you call it shipped): `npm run typecheck` zero errors; `npm run lint` zero warnings; `npm test` covers [HAPPY PATH + 3 EDGE CASES] and all pass; `npm run build` succeeds from a clean checkout. Show the proof: paste the last 10 lines of each command's output.

PROOF OF SHIPPED: a 5-line summary — what changed, files touched, tests added, commands run and their results. If any gate fails, fix it and re-run all four gates; never report shipped with a failing gate.

VARIANTS: [SMALL: single file, skip tests] / [LARGE: add a migration plan and rollback steps].

Changes: added PROOF OF SHIPPED (a 5-line summary — what changed, files touched, tests added, commands run and their results) with the hard rule 'never report shipped with a failing gate; fix it and re-run all four gates', and VARIANTS ([SMALL: single file, skip tests] / [LARGE: add a migration plan and rollback steps]), so the formula now defines 'done' and adapts across project sizes instead of leaving both to the agent.
