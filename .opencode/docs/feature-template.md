# feature-template.md

The shape of every **product doc**, `<docs-root>/features/NNN-<kebab-name>.md`.
A product doc is written for people: a product owner reviews §1, an engineer
reviews §2 and §3, and neither has to read code to do it. It is stack-agnostic:
it names the concern, not the framework.

Each product doc has a companion **build doc**,
`<docs-root>/builds/NNN-<kebab-name>.md`, written from `build-template.md`.
The split is:

- Product doc: what we build, for whom, why this design, and how we will know
  it works. Plain language. No code blocks, no function signatures, no
  file-by-file instructions.
- Build doc: exactly how to build it, step by step, with a validation on every
  step. Written for an executor that makes no design decisions.

`plan-feature` writes both. `implement-feature` executes the build doc and
writes back into the product doc only §4, §5 and the `Status` line.

`{{...}}` marks a placeholder. Replace every one with this project's own
vocabulary: its `<docs-root>`, its domain names from `architecture.md §3`, and
its design rules from `architecture.md §5`.

---

# Feature: NNN — {{short name}}

<!--
File name: <docs-root>/features/NNN-<kebab-name>.md (NNN = the number
init-context allocated when it drafted the outline, or the next unused number
for a request with no outline; 000 is project setup and is never reused).
Written by plan-feature. The file is either created fresh from the request or
expanded in place from an init-context outline (`Status: outline`), whose
content becomes §1. The build instructions live in the build doc named below,
never here. Every section is mandatory; write "None" rather than leaving one
out.
-->

**Status:** draft | approved | building | done
**Author:** plan agent, approved by {{user}}
**Date:** {{YYYY-MM-DD}}
**Architecture version:** commit {{sha}} of `<docs-root>/architecture.md`
**Build doc:** `<docs-root>/builds/NNN-<kebab-name>.md`

---

## 1. Product requirements

### 1.1 Problem
One paragraph. Who has the problem, when it occurs, what it costs them today.

### 1.2 Users and roles
Which roles touch this feature and what each may do. Cover the outsider and
the unauthenticated visitor explicitly, even when the answer is "nothing".

### 1.3 User stories
- As a {{role}}, I want {{capability}} so that {{benefit}}.
- ...

### 1.4 Acceptance criteria
Numbered, observable statements. Each one maps to at least one row in §3.
1. Given ..., when ..., then ...
2. ...

### 1.5 Out of scope
Explicit list of adjacent things this feature does **not** do.

### 1.6 Open questions resolved
Question the plan agent asked, and the answer the user gave. This is the audit
trail for every judgment call, product and engineering alike.

| # | Question | Answer |
| --- | --- | --- |
| Q1 | | |

---

## 2. Design decisions

Plain language. Name modules and directories, not every file. The exact
paths, signatures and schemas are in the build doc.

### 2.1 Design considered
"Design it twice": at least two shapes were considered. State both in two or
three lines each and say why one was chosen. Name the rule in
`architecture.md §5` that drove the decision.

**Option A:** ...
**Option B:** ...
**Chosen:** A, because ...

### 2.2 What changes
One bullet per area. Write "None" for an area this feature does not touch.

- **Data:** {{the new or changed concepts, their key fields in words, their
  uniqueness and state rules}}
- **Behavior and rules:** {{what the system now decides, and where that
  decision lives per `architecture.md §4`}}
- **Screens and routes:** {{each page, endpoint or command a user reaches,
  with its empty and error states}}
- **Access:** {{who may do what, and what an outsider or a non-owner gets
  instead, per `architecture.md §8`}}
- **Background work:** {{jobs, schedules, retries, and what makes each one
  safe to run twice}}
- **Configuration:** {{each new setting, its default, and what breaks when it
  is missing}}

### 2.3 External dependencies
For every external service or API this feature touches: what we rely on it
to do, what the user experiences when it fails, and which module owns the
call. "None" when the feature stays inside the process.

### 2.4 Assumptions and risks
What this plan assumes that the code did not prove, and what the builder will
stop on if the assumption is wrong. "None" with a reason.

---

## 3. How we verify
One row per acceptance criterion; a criterion may have several rows. The kind
is `test` (the project's test suite), `command` (any other check with a
deterministic result) or `human` (a person looks; used only when no command
can observe the result, with the reason). The build doc carries the exact
commands; this table is the same mapping in words.

| AC | What proves it | Kind |
| --- | --- | --- |
| AC1 | {{test name, or the command and its expected result in words}} | test |

---

## 4. Deviations
Filled by the builder. **What** was done differently from the build doc: the
build doc step, what it said, what was built instead. One row per deviation.
Write "None — executed verbatim" if empty.

| # | Build step | Plan said | Built instead |
| --- | --- | --- | --- |
| D1 | | | |

---

## 5. Drifts
Filled by the builder, one entry per deviation in §4. **Why** the plan and
reality diverged, so the next plan does not repeat it. Each drift has a cause:

- `plan-gap` — the plan did not cover a case the code had to handle.
- `stale-context` — the plan described code or schema that had already changed.
- `convention-conflict` — the plan contradicted a rule in `architecture.md` or
  an existing pattern in the nearest similar file.
- `infeasible` — the plan could not pass as written (failing constraint,
  missing dependency, library behavior).
- `unclear-instruction` — the build doc left a decision to the executor, or
  could be read two ways.
- `user-decision` — the user changed the requirement during the build.

```
D1
  Cause: {{one of the six}}
  Evidence: {{file, line, and the failure or conflict that exposed it}}
  Why the plan missed it: {{the specific assumption that was wrong}}
  Fix applied: {{what was changed, as the user approved it}}
  Follow-up: {{none | update architecture.md §N | re-plan as NNN}}
```

Set `Status: done` only after §4 and §5 are filled and every step and every
final check in the build doc passed.
