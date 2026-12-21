<!-- AI_DISCLAIMER v1.0 -->
# Command-Line Contracts

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Spec**: [spec.md](../spec.md) | **Data model**: [data-model.md](../data-model.md)

The command names below are proposals. Tasks may rename them, but the behaviour is the contract.

## `packcheck` — validate a pack

Runs in the required PR status check and on a contributor's machine. It makes no network or AI calls.

**Input**: a path to a course folder, and optional `--installed` to apply installed-pack rules.

**Checks**

| Rule | Result | Spec |
|------|--------|------|
| Required fields missing, wrong types | Fail | FR-008 |
| Duplicate question ID | Fail | FR-008 |
| Question tagged outside the syllabus | Fail | FR-008 |
| Required selections differ from the number of correct options, or a correct option is not an option | Fail | FR-004 |
| Bundled transcript without a rights record | Fail | FR-008 |
| Practice-assessment link that is not the provider's official one | Fail | FR-008 |
| Question version without a valid review record (missing, wrong hash, hash mismatch, result recomputed as `needs-revision`) | Fail | FR-010, FR-011 |
| Question content changed without a version change | Fail | FR-010 |
| Blueprint check due but missing or incomplete | Fail | FR-021, FR-022 |
| Empty sub-skill | Warn | FR-009 |
| Missing or stale blueprint check date (with `--installed`) | Warn | FR-009, FR-018 |
| Weight midpoints that do not total 100% when every domain has a range | Warn | FR-009 |

**Output**: a summary (domains, sub-skills, study items, questions per domain) and one line per finding with the file, the item ID, the rule, and the severity.

**Exit codes**: `0` no failures (warnings allowed); `1` at least one failure; `2` the tool could not run (for example, the folder is unreadable).

*"Blueprint check due"* is the rule in FR-021: pack creation, a change to pack-level metadata, a missing check date, or a date older than six months. Detecting a provider change itself is done by the contributor with AI; the tool checks only that the evidence exists and its values match the pack.

## `packreview` — run the blind AI review

Runs only on a contributor's machine. It is the one tool that calls AI.

**Input**: a path to a question file.

**Behaviour**

1. Build a key-free input: the question, options, required selections, claimed objective, and source references. Omit the correct answers and the explanation.
2. Run GitHub Copilot CLI non-interactively from an empty temporary folder, with tool use restricted, so the AI cannot read the repository (research 3).
3. Ask it to check the current official objective, choose an answer set, argue for the strongest alternative, and cite source passages.
4. Compute the content hash, apply the FR-011 rules, and write `reviews/<question-id>-v<version>.json` matching [review-record.schema.json](./review-record.schema.json).

**Failure behaviour**: if the run cannot finish or its output cannot be parsed, write no passing record, print the reason, and exit non-zero (spec User Story 2, scenario 13).

**Exit codes**: `0` a record was written and its result is `pass`; `1` a record was written and its result is `needs-revision`; `2` the review could not run.

**Limit**: a record is evidence of the process, not proof that the review was blind or correct (spec Assumptions).

## Mock composition library

A .NET library used by the learner app backend. It has no command line.

| Operation | Behaviour |
|-----------|-----------|
| Preview(pack, size, availableQuestions, rotationState) | Returns target counts, actual counts, and warnings. Does not change the rotation state. |
| Start(pack, size, availableQuestions, rotationState) | Returns the same result as the preview when settings and content are unchanged, and returns the new rotation state to save (FR-015). |

**Rejections**: a size that is not a whole number of at least one (FR-015); a pack with no questions (FR-016); a partially weighted pack whose published midpoints exceed 100% (FR-017).

The random source is an input, so tests are repeatable.
