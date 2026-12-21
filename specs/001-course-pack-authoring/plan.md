<!-- AI_DISCLAIMER v1.0 -->
# Implementation Plan: Course-Pack Format and Authoring Pipeline

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Branch**: `001-course-pack-authoring` | **Date**: 2026-12-17 | **Spec**: [spec.md](./spec.md)

**Note**: Created by hand from the plan template because `setup-plan.sh` was not run (see the session decision on `eval`).

## Summary

Define the course-pack format and the checks around it: a pack validator that runs on every
pack pull request, a local authoring tool that starts the blind AI review and records its
result, and a mock-composition calculation that the learner app reuses. The AI-200
Container Apps pilot proves the flow end to end. Learner-facing screens are out of scope.

## Technical Context

**Language/Version**: .NET 10 (LTS) for the validator, the composition logic, and the local authoring tool (owner decision 2026-12-17; version per [research.md](./research.md)).

**Pack format** (owner decision 2026-12-17): structured data is JSON; human-readable text is Markdown.
- JSON: course details, syllabus and weights, questions, review records, and the metadata of each study item.
- Markdown: the lesson text of each study item, stored next to its JSON metadata file.

**Primary Dependencies**: JsonSchema.Net for JSON Schema draft 2020-12 validation. Its MIT licence permits free use subject to including its notice. GitHub Copilot CLI is the AI assistant of the local review tool; a spike must confirm the points in research item 3.

**Storage**: Pack files in this repository, one folder per course (see [data-model.md](./data-model.md)). Rotation state is stored locally by the learner app (SQLite, per constitution).

**Testing**: A .NET test framework (xUnit unless research for tasks finds a reason to change it), with a fixed random source for mock tests.

**Target Platform**: Contributor machines and the repository's PR checks; learner app in Docker (constitution).

**Project Type**: Content format plus command-line tools plus a library reused by the web app.

**Performance Goals**: N/A. Pack checks should finish in seconds for a pack of hundreds of questions.

**Constraints**: Free resources only; any cost needs owner approval. Learner app stays offline and never calls AI. PR checks run on GitHub (owner decision 2026-12-17); the validator stays a normal command, so another host can run it later.

**Scale/Scope**: A few courses, each with tens of domains and sub-skills and up to hundreds of questions.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design on 2026-12-17.*

| Principle | Status | Note |
|-----------|--------|------|
| I. Local-First Privacy | Pass | Learner app has no network or AI calls. Only `packreview` calls AI, on a contributor's machine. |
| II. Honest Learning Claims | Pass | Mock estimates are labelled as product choices, not official weights. |
| III. Courses as Content Packs | Pass | Packs are data. Questions are AI-authored, pass one blind AI review, and the owner approves the PR process. |
| IV. Accessible and On-Brand | N/A | No user-facing screens in this feature. |
| V. Rules Live in Specs | Pass | Mock rules are in the spec; packs may override per-course values. |
| VI. Durable Local Data | Pass | Rotation state survives restarts (FR-015). |
| VII. Evolve in Small Steps | Pass | The owner approved the Copilot AI credit cost on 2026-12-17. JsonSchema.Net has an MIT licence; its notice and dependency licences must be preserved and checked. |

Gate result: no violation and no open item.

## Project Structure

### Documentation (this feature)

```text
specs/001-course-pack-authoring/
├── plan.md              # This file
├── research.md          # Phase 0 output
├── data-model.md        # Phase 1 output
├── quickstart.md        # Phase 1 output
├── contracts/           # Phase 1 output
└── tasks.md             # Phase 2 output (/speckit-tasks)
```

### Source Code (repository root)

```text
courses/
└── ai-200/                          # Pack files (data-model.md)
schemas/                             # Final copies of the JSON Schemas in contracts/
src/
├── SopraCertCoach.Packs/            # Pack model, validation rules, mock composition (shared library)
├── SopraCertCoach.PackCheck/        # `packcheck` command
└── SopraCertCoach.PackReview/       # `packreview` command
tests/
├── SopraCertCoach.Packs.Tests/      # Validation and mock composition tests
├── SopraCertCoach.PackCheck.Tests/
└── SopraCertCoach.PackReview.Tests/
```

The PR check is a GitHub Actions workflow that runs `packcheck`. Before adding it, check this repository's rules for `.github/workflows/`, which already holds agent workflow definitions.

**Structure Decision**: Three .NET projects. A shared library holds the rules, so the tools and the learner app give the same results. The learner app itself is a later feature and will reference the library.

## Complexity Tracking

No constitution violations to justify.
