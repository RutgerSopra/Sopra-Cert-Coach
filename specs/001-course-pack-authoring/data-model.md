<!-- AI_DISCLAIMER v1.0 -->
# Data Model: Course-Pack Format and Authoring Pipeline

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Date**: 2026-12-17 | **Spec**: [spec.md](./spec.md) | **Plan**: [plan.md](./plan.md)

File formats follow the owner's rule: structured data is JSON, human-readable text is Markdown.

## Pack folder layout

```text
courses/<course-id>/
├── course.json            # Course Pack: details, levels, exam facts, check date, links
├── syllabus.json          # Domains, sub-skills, weight ranges
├── blueprint-check.json   # Blueprint Check evidence (when due)
├── study-items/
│   ├── <item-id>.json     # Study Item metadata
│   └── <item-id>.md       # Study Item lesson text
├── questions/<question-id>.json
└── reviews/<question-id>-v<version>.json
```

## Entities

### Course Pack (`course.json`)

| Field | Rule |
|-------|------|
| id, title, provider, examCode | Required text. `id` is unique across installed packs. |
| language | Required. |
| startingLevel, targetLevel | Required, each with a short description (FR-001). |
| examFacts | Duration, pass reference, score range. Include each one the provider publishes (FR-001). |
| blueprintCheckedOn | Date. Required for a pack PR. An installed pack without it warns (FR-009, FR-018). |
| officialSourceUrl | Required. |
| practiceAssessmentUrl | Optional, at most one, and only the provider's official link (FR-005). |
| ruleOverrides | Optional per-course values for learning rules defined by later specs (FR-006). |

### Domain and Sub-skill (`syllabus.json`)

| Field | Rule |
|-------|------|
| domain.code | Unique within the pack (for example `DOM-1`). |
| domain.weight | `{ min, max }` percentages, or `unpublished` (FR-001, FR-017). |
| subSkill.code | Unique within the pack. Belongs to exactly one domain. |

A sub-skill with no study items or questions is valid (empty state).

### Study Item (`study-items/<id>.json` + `.md`)

| Field | Rule |
|-------|------|
| id, subSkill | Required. One sub-skill (FR-002). |
| sources | At least one `{ url, attribution }` (FR-002). |
| videoLinks, transcriptLinks | Optional links. No rights record is needed (FR-003). |
| bundledTranscript | Optional `{ file, rightsRecord }`. `rightsRecord` is required when present (FR-003, FR-008). |

### Question (`questions/<id>.json`)

| Field | Rule |
|-------|------|
| id | Stable. Unique within the pack (FR-008). |
| version | Whole number from 1. Any change to the content creates a new version. |
| domain, subSkill | Must exist in the syllabus; the sub-skill must belong to the domain (FR-008). |
| options | At least two distinct options, each `{ id, text }` (FR-004). |
| requiredSelections | Whole number from 1. Must equal the number of correct options (FR-004). |
| correct | Option ids. Each must exist in `options` (FR-004). |
| explanation | Required text. |
| sources | At least one `{ url, passage? }` (FR-004). |
| objective | The published objective that the question tests (FR-010). |

State: `draft` → `needs-revision` or `reviewed` → `approved` (owner approval of the PR) → `merged`. An edit returns it to `draft` with a new version. A flag outcome can move it to `removed` (FR-013).

### AI Review Record (`reviews/<question-id>-v<version>.json`)

| Field | Rule |
|-------|------|
| questionId, questionVersion | Must match the question (FR-010). |
| contentHash | SHA-256 of the question's canonical content. Must match, or the record is outdated (research 3b). |
| sessionRef | Identifier of the review session. Not a credential or chat transcript (FR-010). |
| objective | `{ guideUrl, objective, testsObjective }` (FR-010, FR-011). |
| chosenAnswers | The reviewer's answer set, chosen without the key. |
| strongestAlternative | `{ answers, holdsUp }` (FR-010). |
| sourcePassages | At least one `{ url, passage }` (FR-010). |
| result | `pass` or `needs-revision`. Derived by the rules below. |

`result` is `needs-revision` when `chosenAnswers` differs from `correct`, `testsObjective` is false, `holdsUp` is true, or there is no source passage (FR-011). The PR check recomputes `result` and does not trust the stored value.

### Blueprint Check (`blueprint-check.json`)

Evidence for FR-021 and FR-022: official URL and section, provider revision or effective date if published, date checked, and a list of `{ field, officialValue, packValue }`. Unpublished information is marked `unpublished`. Required when the full comparison is due.

### Flag

A GitHub issue or pull request. It names the course, question ID and version, and the problem (FR-013). Its outcome is recorded against the question: `corrected` (new version), `removed` (with a reason), or `closed` (with an explanation). The outcome is stored in the question's history file or the PR record. *The exact storage is chosen in tasks.*

### Mock Composition (computed, not stored)

Input: pack, requested size (whole number ≥ 1), available questions per domain, rotation state. Output: target count per domain, actual count per domain, warnings. Rules: FR-015 to FR-017. Previews do not change the rotation state.

### Rotation State (learner app, SQLite)

| Field | Rule |
|-------|------|
| courseId | One row per course (FR-015). |
| cycleOrder | Randomized order of the course's domains for the current cycle. |
| position | Index of the next domain in `cycleOrder`. |

State changes only when a mock starts. It survives restarts.

## Relationships

- A Course Pack has many Domains; a Domain has many Sub-skills.
- A Study Item and a Question each belong to one Sub-skill.
- A Question version has one AI Review Record.
- A Blueprint Check belongs to one Course Pack.
- A Course Pack has one Rotation State per learner installation.
