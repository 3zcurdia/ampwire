# build-template.md

The shape of every **build doc**, `<docs-root>/builds/NNN-<kebab-name>.md`.
A build doc is the instruction set that `implement-feature` executes; its
companion product doc, `<docs-root>/features/NNN-<kebab-name>.md`, says what
and why. The build doc says exactly how.

Who writes it and who reads it decides its style. The planner writes it in a
long discussion between the user and a strong model. The executor may be a
smaller model whose only job is to follow it. Write for a reader who knows
nothing except this doc and the files it names, and who must never have to
make a design decision:

- **Self-contained.** The executor reads this doc and the files in §2.2, nothing
  else. Copy commands, conventions and external contracts into the doc. Never
  write "see architecture.md" or "as discussed".
- **No decision left open.** Write out every name, path, signature, schema,
  column, route, config key, error message, copy string and test case. Give
  complete code for anything that carries a decision: data shapes, migrations,
  public signatures, configuration, test names and their assertions. Leave only
  straightforward function bodies to the executor, and describe each as
  numbered behavior.
- **One action per line, imperative mood.** Do not use these words:
  "appropriate", "as needed", "if necessary", "similar to", "etc.", "and so
  on", "handle errors", "clean up", "make sure", "TBD". Every "if" names what
  to do in both cases.
- **Small steps.** One step is one commit-sized change, usually three files or
  fewer. Tests come before the code they cover.
- **Every step ends with a validation**: a command, and the exact result that
  counts as a pass.

Validation, in order of preference:

1. **The project's test suite**, running the tests the step added.
2. **Any other command with a deterministic result**: a typecheck or build exit
   code, a script, a CLI run with its expected output, an HTTP request to the
   running app with its expected status and body, a grep that must match or must
   not match, a database query with its expected row.
3. **A human check**, only when no command can observe the result (visual
   layout, an email in a real inbox, a third-party dashboard). Write exactly
   what the person must look at and what they must see, and say why no command
   can prove it. The executor stops and asks; it never confirms a human check
   itself.

"Looks right", "works" and "no errors" without a command are never an expected
result. When the project has no test runner, every step still has a validation
from level 2 or 3, and a step that installs a runner comes first if the product
doc's §3 relies on tests.

`{{...}}` marks a placeholder. `plan-feature` fills it per feature. §1 is
copied into every build doc verbatim; never edit it there.

---

# Build: NNN — {{short name}}

<!--
File name: <docs-root>/builds/NNN-<kebab-name>.md, same NNN and name as the
product doc. Written by plan-feature after both interviews. Executed by
implement-feature, top to bottom, with no design decisions of its own. The
status of the feature lives in the product doc only.
-->

**Product doc:** `<docs-root>/features/NNN-<kebab-name>.md`
**Planned:** {{YYYY-MM-DD}} at commit {{sha}}
**Steps:** {{count}}

---

## 1. Rules for the executor

Copy this section verbatim into every build doc.

1. Do the steps in §4 in order, one at a time. Do not skip, reorder or merge
   steps.
2. Do exactly what a step says. Do not add files, dependencies, refactors or
   improvements that the step does not name.
3. Change only the files that the step lists under **Files**.
4. When a step has tests, write the tests first.
5. After each step, run its **Validate** command and paste the last lines of
   its output.
6. The step passes only when the output matches **Expect**. Any other result
   is a fail.
7. On a fail, read **If it fails**, fix the code you wrote in this step, and
   validate again. After 3 failed attempts, stop and report.
8. To get a pass, never rename or delete a test, weaken an assertion, edit a
   **Validate** command, or change a name or signature that this doc writes
   out.
9. Stop and report, without guessing, when: an instruction is unclear; an
   instruction conflicts with the code you find; a file, function, column or
   route that the step expects does not exist; a step needs a file or a
   dependency it does not list; a validation fails 3 times; a step asks for a
   human check.
10. A report gives: the step number, the instruction, what you found (file and
    line, or the command output), and the smallest change that would fix it.
    Then wait for the user.
11. Function bodies are the only thing you design. Keep them short, readable
    top to bottom, and in the style of the files in §2.2.

## 2. Context

### 2.1 Goal
{{Two sentences, in user terms: what this build delivers and for whom. Taken
from the product doc §1.1 and §1.3.}}

### 2.2 Read before step 1
{{Every existing file the executor reads before it starts, and what to take
from each. The nearest existing implementation of the same shape comes first:
the executor copies its style. "None" only for a project with no code yet.}}

- `{{path}}` — {{what to copy from it: structure, naming, test style}}

### 2.3 Commands
{{Copied verbatim from architecture.md §2. Add the command that runs one test
file, because steps use it.}}

| Purpose | Command | Pass |
| --- | --- | --- |
| Run one test file | `{{command}} {{path}}` | {{exit 0, all tests in the file pass}} |
| Run all tests | `{{command}}` | {{exit 0, the summary line reads ...}} |
| Lint | `{{command}}` | {{exit 0, no errors}} |
| Typecheck or build | `{{command}}` | {{exit 0}} |

### 2.4 Conventions
{{The rules from architecture.md §4 to §8 that this build could break, each
one short and checkable. Quote them; do not point at them.}}

1. {{rule, and how to tell it is kept}}

## 3. Preconditions
Check these before step 1. If one fails, stop and report. Do not fix it.

| Check | Command | Expect |
| --- | --- | --- |
| Clean working tree | `git status --short` | empty output |
| Base is green | `{{run all tests or verify command}}` | {{pass result}} |
| {{dependency, file, env var or table this build needs}} | `{{command}}` | {{result}} |

## 4. Steps

### Step 1 — {{title}}
**Covers:** {{AC numbers from the product doc, or "setup"}}
**Files:**
- create `{{path}}`
- edit `{{path}}` — {{the function, block or section that changes}}

**Do:**
1. {{instruction}}
2. {{instruction}}

```{{language}}
{{exact code wherever it carries a decision: the schema, the migration, the
public signature, the config entry, the test names with their setup and
assertions}}
```

**Red check:** {{only when the step adds tests — run `{{command}}` after
writing the tests and before writing the code; the new tests must fail with
{{expected failure}}. Otherwise delete this line.}}
**Validate:** `{{command}}`
**Expect:** {{the exact pass condition: exit 0; "4 passed, 0 failed"; output
contains "..."; HTTP 201 with body {...}; grep prints no lines}}
**If it fails:** {{the most likely cause and where to look, or "stop and
report"}}

### Step 2 — {{title}}
{{Same shape.}}

### Step N — Update architecture.md
**Covers:** docs
**Files:**
- edit `<docs-root>/architecture.md`

**Do:**
1. {{each exact edit: the §1 status row that flips to `built`, and every
   name, table or rule that changed, written out as the new text}}

**Validate:** `grep -n "{{text of the edited row}}" <docs-root>/architecture.md`
**Expect:** {{the line prints and reads `built`}}
**If it fails:** stop and report.

## 5. Final validation
Run every check in order after the last step. All must pass. Paste the summary
line of each.

| # | Command | Expect |
| --- | --- | --- |
| 1 | `{{lint}}` | {{pass}} |
| 2 | `{{typecheck or build}}` | {{pass}} |
| 3 | `{{run all tests}}` | {{pass}} |
| 4 | `{{grep or command for the rule from §2.4 this build could break}}` | {{result}} |

Acceptance criteria. Each one must be proven by a check that passed. Same
mapping as the product doc §3, with the exact commands.

| AC | Proven by | Command | Expect |
| --- | --- | --- | --- |
| AC1 | `{{test name}}` | `{{command}}` | {{pass}} |
| AC2 | human check: {{what to look at}} | — | {{what the person must see}} |
