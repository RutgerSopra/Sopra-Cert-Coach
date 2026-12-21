<!-- AI_DISCLAIMER v1.0 -->
# Tasks: Course-Pack Format and Authoring Pipeline

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Input**: Design documents in `specs/001-course-pack-authoring/`

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md), [research.md](./research.md), [data-model.md](./data-model.md), [contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: Automated tests are included because the constitution requires tests for implemented rules, including boundary values and sparse content.

**Organization**: Tasks are grouped by the five user stories in the feature specification.

## Phase 1: Setup

**Purpose**: Create the .NET solution and project structure defined in the implementation plan.

- [ ] T001 Create the `SopraCertCoach.sln` solution and the `src/SopraCertCoach.Packs/`, `src/SopraCertCoach.PackCheck/`, `src/SopraCertCoach.PackReview/`, and three `tests/` projects from [plan.md](./plan.md).
- [ ] T002 Add the .NET 10 target framework, test runner, and JsonSchema.Net dependency to the project files; verify the selected package version and transitive dependencies use permissive licences and preserve the MIT notice in `src/SopraCertCoach.Packs/SopraCertCoach.Packs.csproj` and `THIRD-PARTY-NOTICES.md`.
- [ ] T003 [P] Create the pack, schema, documentation, and test directory structure in `courses/`, `schemas/`, `docs/`, and `tests/` as defined in [plan.md](./plan.md).

## Phase 2: Foundational

**Purpose**: Implement shared infrastructure required by pack validation, review, and composition.

- [ ] T004 Implement shared JSON loading, draft 2020-12 schema evaluation, and structured validation findings in `src/SopraCertCoach.Packs/SchemaValidation/`.
- [ ] T005 Implement consistent error formatting and process exit handling for the local tools in `src/SopraCertCoach.PackCheck/` and `src/SopraCertCoach.PackReview/`.
- [ ] T006 [P] Configure the three test projects to run with the solution test command and add a small valid/invalid JSON schema fixture pair in `tests/SopraCertCoach.Packs.Tests/`.

## Phase 3: User Story 1 - Author a course pack (Priority: P1) - MVP

**Goal**: Define and validate a source-attributed course pack, its syllabus, study items, exam facts, and required blueprint evidence.

**Independent Test**: Run `packcheck` against a minimal AI-200 pack with one domain, one sub-skill, one attributed study item, one question with a valid review record, and a blueprint check. Confirm it passes and reports counts. Remove the study-item source and confirm that it fails with the item and missing field named.

### Tests for User Story 1

- [ ] T007 [P] [US1] Add pack validation tests for missing required metadata, invalid syllabus references, duplicate question IDs, missing study-item sources, and bundled transcript rights records in `tests/SopraCertCoach.Packs.Tests/PackValidationTests.cs`.
- [ ] T008 [P] [US1] Add tests for empty sub-skill warnings, installed-pack missing or stale dates, published-weight midpoint warnings, and blueprint evidence failures in `tests/SopraCertCoach.Packs.Tests/BlueprintValidationTests.cs`.

### Implementation for User Story 1

- [ ] T009 [P] [US1] Add `CoursePack` and `Domain`/`Sub-skill` schemas in `schemas/course.schema.json` and `schemas/syllabus.schema.json`; define fields using [data-model.md](./data-model.md): `Course Pack.id`, `Course Pack.title`, `Course Pack.provider`, `Course Pack.examCode`, `Course Pack.language`, `Course Pack.startingLevel`, `Course Pack.targetLevel`, `Course Pack.examFacts`, `Course Pack.blueprintCheckedOn`, `Course Pack.officialSourceUrl`, `Course Pack.practiceAssessmentUrl`, `Course Pack.ruleOverrides`, `domain.code`, `domain.weight`, and `subSkill.code`.
- [ ] T010 [P] [US1] Add the `Study Item` and `Blueprint Check` schemas in `schemas/study-item.schema.json` and `schemas/blueprint-check.schema.json`; define fields using [data-model.md](./data-model.md): `Study Item.id`, `Study Item.subSkill`, `Study Item.sources`, `Study Item.videoLinks`, `Study Item.transcriptLinks`, `Study Item.bundledTranscript`, `Blueprint Check.officialUrl`, `Blueprint Check.section`, `Blueprint Check.providerRevision`, `Blueprint Check.effectiveDate`, `Blueprint Check.checkedOn`, and `Blueprint Check.values` (`field`, `officialValue`, `packValue`).
- [ ] T011 [US1] Implement course-pack and syllabus deserialization and validation in `src/SopraCertCoach.Packs/Models/`; enforce the constrained fields cited in [data-model.md](./data-model.md): `Course Pack.id`, `Course Pack.title`, `Course Pack.provider`, `Course Pack.examCode`, `Course Pack.language`, `Course Pack.startingLevel`, `Course Pack.targetLevel`, `Course Pack.examFacts`, `Course Pack.blueprintCheckedOn`, `Course Pack.officialSourceUrl`, `Course Pack.practiceAssessmentUrl`, `Course Pack.ruleOverrides`, `domain.code`, `domain.weight`, and `subSkill.code`.
- [ ] T012 [US1] Implement cross-file validation for syllabus membership, sub-skill ownership, question references, duplicate question IDs, source attribution, bundled transcript rights, and the optional official practice-assessment link in `src/SopraCertCoach.Packs/PackValidator.cs`; enforce [data-model.md](./data-model.md): `Study Item.id`, `Study Item.subSkill`, `Study Item.sources`, `Study Item.videoLinks`, `Study Item.transcriptLinks`, and `Study Item.bundledTranscript`.
- [ ] T013 [US1] Implement `packcheck` input handling, summary counts, finding output, exit codes, and the `--installed` mode in `src/SopraCertCoach.PackCheck/Program.cs`.
- [ ] T014 [US1] Validate required blueprint-check evidence, its date, official-versus-pack values, and unresolved discrepancies for pull requests in `src/SopraCertCoach.Packs/BlueprintCheckValidator.cs`; enforce [data-model.md](./data-model.md): `Blueprint Check.officialUrl`, `Blueprint Check.section`, `Blueprint Check.providerRevision`, `Blueprint Check.effectiveDate`, `Blueprint Check.checkedOn`, and `Blueprint Check.values` (`field`, `officialValue`, `packValue`). Do not make network or AI calls from `packcheck`.
- [ ] T015 [US1] Add warning behavior for empty sub-skills, installed packs with missing or stale blueprint dates, and non-100% midpoint totals when every domain has published weights in `src/SopraCertCoach.Packs/PackValidator.cs`.
- [ ] T016 [US1] Write the contributor guide for pack layout, source attribution, linked versus bundled transcripts, official-source comparisons, and local validation in `docs/course-pack-authoring.md`.
- [ ] T017 [US1] Add the required GitHub pull-request check for changed course packs in `.github/workflows/course-pack-check.yml`; preserve existing station workflow definitions and verify that the Actions workflow does not conflict with `.github/workflows/_schema.md`.

**Checkpoint**: A minimal pack passes validation, seeded defects fail with useful findings, and the PR check runs the same validator.

## Phase 4: User Story 2 - AI question authoring and review (Priority: P1)

**Goal**: Create original questions and run a separate blind AI review for each new or changed question version.

**Independent Test**: Run `packreview` on one clear question and one deliberately ambiguous question. Confirm the clear question receives a passing record, the ambiguous question needs revision, and an edited question without a fresh matching record fails `packcheck`.

### Tests for User Story 2

- [ ] T018 [P] [US2] Add tests for question schema constraints and cross-field rules, including selection count, answer option membership, unique option IDs, and source presence in `tests/SopraCertCoach.Packs.Tests/QuestionValidationTests.cs`; cite [data-model.md](./data-model.md): `Question.version`, `Question.options`, `Question.requiredSelections`, `Question.correct`, and `Question.sources`.
- [ ] T019 [P] [US2] Add review-record tests for answer-set mismatch, wrong objective, defensible alternatives, missing cited passages, stale hashes, wrong versions, and missing records in `tests/SopraCertCoach.Packs.Tests/ReviewRecordTests.cs`; cite [data-model.md](./data-model.md): `AI Review Record.questionId`, `AI Review Record.questionVersion`, `AI Review Record.contentHash`, `AI Review Record.sessionRef`, `AI Review Record.objective`, `AI Review Record.chosenAnswers`, `AI Review Record.strongestAlternative`, `AI Review Record.sourcePassages`, and `AI Review Record.result`.
- [ ] T020 [P] [US2] Add process-runner tests with a fake Copilot CLI for successful output, malformed output, unavailable CLI, timeout, non-zero exit, and confirmation that no answer key or explanation enters the review input in `tests/SopraCertCoach.PackReview.Tests/ReviewProcessTests.cs`.

### Implementation for User Story 2

- [ ] T021 [US2] Run the research spike and record in `specs/001-course-pack-authoring/research.md` whether Copilot CLI can start a fresh non-interactive session, run from an empty temporary directory, restrict tool use, and return parseable output; do not implement a passing fallback if any safety condition cannot be met.
- [ ] T022 [US2] Add the question schema to `schemas/question.schema.json` from [contracts/question.schema.json](./contracts/question.schema.json), preserving the contract's multiple-choice constraints; cite [data-model.md](./data-model.md): `Question.id`, `Question.version`, `Question.domain`, `Question.subSkill`, `Question.options`, `Question.requiredSelections`, `Question.correct`, `Question.explanation`, `Question.sources`, and `Question.objective`.
- [ ] T023 [US2] Add the review-record schema to `schemas/review-record.schema.json` from [contracts/review-record.schema.json](./contracts/review-record.schema.json); cite [data-model.md](./data-model.md): `AI Review Record.questionId`, `AI Review Record.questionVersion`, `AI Review Record.contentHash`, `AI Review Record.sessionRef`, `AI Review Record.objective`, `AI Review Record.chosenAnswers`, `AI Review Record.strongestAlternative`, `AI Review Record.sourcePassages`, and `AI Review Record.result`.
- [ ] T024 [US2] Implement canonical question-content serialization and SHA-256 hashing in `src/SopraCertCoach.Packs/QuestionContentHasher.cs`; include the exact fields listed for the question hash in [research.md](./research.md) and cite [data-model.md](./data-model.md): `Question.id`, `Question.version`, `Question.options`, `Question.requiredSelections`, `Question.correct`, `Question.explanation`, and `Question.sources`.
- [ ] T025 [US2] Implement review-record validation and recompute the review result from the chosen answers, objective match, alternative answer, and cited passages in `src/SopraCertCoach.Packs/ReviewRecordValidator.cs`; enforce [data-model.md](./data-model.md): `AI Review Record.questionId`, `AI Review Record.questionVersion`, `AI Review Record.contentHash`, `AI Review Record.sessionRef`, `AI Review Record.objective`, `AI Review Record.chosenAnswers`, `AI Review Record.strongestAlternative`, `AI Review Record.sourcePassages`, and `AI Review Record.result`.
- [ ] T026 [US2] Implement the key-free review prompt from the question, options, required selections, claimed objective, and source references in `src/SopraCertCoach.PackReview/ReviewPromptBuilder.cs`; omit the answer key, explanation, and authoring conversation as required by [contracts/cli-contracts.md](./contracts/cli-contracts.md).
- [ ] T027 [US2] Implement the restricted Copilot CLI process runner in `src/SopraCertCoach.PackReview/CopilotReviewRunner.cs`; use a fresh process in an empty temporary folder, allow only the approved inputs, apply the researched per-run credit limit, and return a failure if isolation or tool restrictions cannot be enforced.
- [ ] T028 [US2] Implement `packreview` input validation, response parsing, record writing, failure output, and exit codes in `src/SopraCertCoach.PackReview/Program.cs`; do not write a passing record when review execution or parsing fails.
- [ ] T029 [US2] Extend `packcheck` to require a valid passing review for the exact question version and content hash, and reject question edits without a version increment in `src/SopraCertCoach.Packs/PackValidator.cs`; enforce [data-model.md](./data-model.md): `Question.id`, `Question.version`, `Question.domain`, `Question.subSkill`, `Question.options`, `Question.requiredSelections`, `Question.correct`, `Question.explanation`, `Question.sources`, and `Question.objective`.
- [ ] T030 [US2] Document original-question authoring, review execution, review-record evidence, version updates, and the limits of AI review in `docs/course-authoring.md`; state that real exam questions, dumps, and third-party practice exam content must not be copied.

**Checkpoint**: A passing review record is bound to the exact question content and version; failures never produce a passing record.

## Phase 5: User Story 3 - Flag a question through a pull request (Priority: P2)

**Goal**: Let developers report a specific question-version problem and record an owner-approved correction, removal, or explained closure.

**Independent Test**: Submit a flag with each required field, then resolve examples by correction, removal, and explained closure. Confirm incomplete flags identify missing fields and each outcome is traceable.

### Tests for User Story 3

- [ ] T031 [P] [US3] Add tests for incomplete flags and each allowed flag outcome, including required removal reasons and closure explanations, in `tests/SopraCertCoach.Packs.Tests/QuestionHistoryTests.cs`.

### Implementation for User Story 3

- [ ] T032 [P] [US3] Add a GitHub issue form that asks for course ID, question ID, question version, and problem description in `.github/ISSUE_TEMPLATE/question-flag.yml`.
- [ ] T033 [US3] Define a question-history JSON schema for corrected, removed, and closed flag outcomes in `schemas/question-history.schema.json`, following the `Flag` entity and its three resolution outcomes in [data-model.md](./data-model.md) and [spec.md](./spec.md) FR-013.
- [ ] T034 [US3] Implement question-history validation and associate each recorded outcome with its course, question, and version in `src/SopraCertCoach.Packs/QuestionHistoryValidator.cs`.
- [ ] T035 [US3] Extend `packcheck` to reject malformed question-history records and to require a new version and review record after a correction in `src/SopraCertCoach.Packs/PackValidator.cs`.
- [ ] T036 [US3] Document the repository-owner steps for approving a corrected version, removing a question with a reason, or closing a flag with an explanation in `docs/question-flagging.md`.

**Checkpoint**: Every flag outcome can be traced to the question version and includes the required owner decision evidence.

## Phase 6: User Story 4 - Verify mock exam composition against official weights (Priority: P2)

**Goal**: Calculate mock question targets and actual counts, apply per-course tie rotation, and report warnings and shortfalls.

**Independent Test**: Verify AI-200 mock sizes 1, 10, 40, and 50 against hand-calculated targets. Also verify the 43-question warning, invalid sizes, partial and unpublished weights, shortages, preview stability, and saved rotation.

### Tests for User Story 4

- [ ] T037 [P] [US4] Add deterministic tests for normalized midpoint targets, partial weights, unpublished weights, largest-remainder rounding, rotating ties, and impossible partial weights in `tests/SopraCertCoach.Packs.Tests/MockTargetTests.cs`.
- [ ] T038 [P] [US4] Add tests for empty banks, invalid sizes, per-domain shortages, proportional replacement allocation, zero-target replacement ties, out-of-range actual shares, preview stability, course isolation, and rotation persistence in `tests/SopraCertCoach.Packs.Tests/MockCompositionTests.cs`.

### Implementation for User Story 4

- [ ] T039 [US4] Implement validated mock-size inputs and target allocation for full, partial, and unpublished weight modes in `src/SopraCertCoach.Packs/MockComposition/MockTargetAllocator.cs`; cite [data-model.md](./data-model.md): `domain.weight`.
- [ ] T040 [US4] Implement deterministic largest-remainder allocation and injectable randomized tie order in `src/SopraCertCoach.Packs/MockComposition/TieRotation.cs`; cite [spec.md](./spec.md) FR-015 and FR-017 for cycle, skip, and reshuffle behavior.
- [ ] T041 [US4] Implement per-course persisted rotation state with `courseId`, `cycleOrder`, and `position` in `src/SopraCertCoach.Packs/MockComposition/RotationState.cs`; cite [data-model.md](./data-model.md): `Rotation State.courseId`, `Rotation State.cycleOrder`, and `Rotation State.position`.
- [ ] T042 [US4] Implement shortage replacement without question repetition, proportional to original target counts, with even allocation and rotating ties when remaining domains have zero targets in `src/SopraCertCoach.Packs/MockComposition/ShortfallAllocator.cs`.
- [ ] T043 [US4] Implement preview and start operations, actual-share range checks, warnings, shorter mocks when the bank is too small, and rejection when no questions exist or partial midpoints exceed 100% in `src/SopraCertCoach.Packs/MockComposition/MockComposer.cs`.
- [ ] T044 [US4] Add the composition API contract for preview and start operations in `specs/001-course-pack-authoring/contracts/cli-contracts.md`, including the no-mutation preview rule and the persisted state returned by start.

**Checkpoint**: Mock targets add up to the requested size before shortages; selected questions do not repeat; previews do not advance rotation; starting a mock saves only that course's state.

## Phase 7: User Story 5 - AI-200 Container Apps pilot (Priority: P3)

**Goal**: Prove the authoring and review pipeline with one sourced AI-200 lesson, one original question, and one ambiguous draft.

**Independent Test**: Run the pilot pack checks and review process. Confirm the real question passes with source evidence, the trap needs revision, the lesson contains its worked incident and Python-reading note, and the owner can approve the process.

### Tests for User Story 5

- [ ] T045 [P] [US5] Add pilot-pack acceptance tests for the objective mapping, source attribution, lesson sections, C# example note, and question-to-syllabus references in `tests/SopraCertCoach.PackCheck.Tests/Ai200PilotTests.cs`.

### Implementation for User Story 5

- [ ] T046 [US5] Add the AI-200 course, syllabus, and dated blueprint evidence in `courses/ai-200/course.json`, `courses/ai-200/syllabus.json`, and `courses/ai-200/blueprint-check.json`; cite [data-model.md](./data-model.md): `Course Pack.examCode`, `Course Pack.blueprintCheckedOn`, `Course Pack.officialSourceUrl`, and `domain.weight`.
- [ ] T047 [US5] Add the Container Apps worked-incident study item and Markdown lesson in `courses/ai-200/study-items/container-apps-troubleshooting.json` and `courses/ai-200/study-items/container-apps-troubleshooting.md`; cite [data-model.md](./data-model.md): `Study Item.id`, `Study Item.subSkill`, `Study Item.sources`, and `Study Item.bundledTranscript`.
- [ ] T048 [US5] Create one original practice question and one deliberately ambiguous trap for the published Container Apps objective in `courses/ai-200/questions/`; cite [data-model.md](./data-model.md): `Question.id`, `Question.version`, `Question.domain`, `Question.subSkill`, `Question.options`, `Question.requiredSelections`, `Question.correct`, `Question.explanation`, `Question.sources`, and `Question.objective`.
- [ ] T049 [US5] Run the independent review for each pilot question and store the passing or needs-revision records in `courses/ai-200/reviews/`; cite [data-model.md](./data-model.md): `AI Review Record.questionId`, `AI Review Record.questionVersion`, `AI Review Record.contentHash`, `AI Review Record.sessionRef`, `AI Review Record.objective`, `AI Review Record.chosenAnswers`, `AI Review Record.strongestAlternative`, `AI Review Record.sourcePassages`, and `AI Review Record.result`.
- [ ] T050 [US5] Add pilot source and question-review evidence for owner process approval in `courses/ai-200/README.md`.

**Checkpoint**: The pilot proves the content format, independent review gate, and owner process approval without claiming a pass guarantee.

## Phase 8: Polish and Cross-Cutting Concerns

**Purpose**: Complete operational documentation and run the complete validation scenarios.

- [ ] T051 [P] Document GitHub branch protection, required status checks, code-owner approval, stale-approval dismissal, and administrator bypass restrictions in `docs/pack-publishing.md`.
- [ ] T052 Run all scenarios in [quickstart.md](./quickstart.md), record actual commands and results in `docs/course-pack-authoring.md`, and fix any failures in the relevant implementation files.
- [ ] T053 Verify all implemented validation, review, flag, and mock-composition rules have automated boundary and sparse-content coverage in `tests/`.
- [ ] T054 Verify the complete pilot and ensure source attributions are present and no real exam, exam dump, or third-party practice-exam questions were copied in `courses/ai-200/`.

## Dependencies and Execution Order

### Phase Dependencies

- **Setup**: No dependencies.
- **Foundational**: Depends on Setup; blocks user-story implementation.
- **User Story 1**: Depends on the shared schema and diagnostics foundation; MVP.
- **User Story 2**: Depends on the pack and question formats from User Story 1.
- **User Story 3**: Depends on question IDs and versions from User Story 1 and the review gate from User Story 2.
- **User Story 4**: Depends on the course and domain model from User Story 1.
- **User Story 5**: Depends on the pack format from User Story 1 and review process from User Story 2.
- **Polish**: Depends on all selected stories.

### User Story Completion Order

```text
Setup -> Foundational -> US1 -> US2 -> US3
                            \-> US4
                     US1 + US2 -> US5
```

US3 and US4 can proceed in parallel after their listed prerequisites. US5 starts after US1 and US2. US2 and US1 share schema and validator files, so do not edit those files in parallel.

### Parallel Opportunities

- Setup: T003 can run alongside T001 after the planned paths are confirmed.
- US1: T007 and T008 can run in parallel; T009 and T010 can run in parallel.
- US2: T018 and T019 can run in parallel; T020 can run in parallel with them.
- US3: T032 and T031 can run in parallel.
- US4: T037 and T038 can run in parallel.
- US5: T045 can be written before the pilot data files are complete; T047 and T048 can be authored in parallel after T046.
- Polish: T051 can run in parallel with T053 after the stories are implemented.

## Implementation Strategy

### MVP First

1. Complete Setup and Foundational tasks.
2. Complete User Story 1 and validate a minimal pack independently.
3. Complete User Story 2 and validate fresh review records for passing and ambiguous questions.
4. Stop for owner review before expanding to flags, mock composition, and the pilot.

### Incremental Delivery

1. Deliver the pack format and deterministic checks (US1).
2. Add independent AI question review and its PR gate (US2).
3. Add question flagging (US3) and mock composition (US4) as separate increments.
4. Use the AI-200 pilot (US5) to validate the full authoring process.
5. Complete publishing guidance and full quickstart validation.

## Completion Notes

- The task setup script was not run because it evaluates generated shell text. This task list uses the repository's existing template and the approved feature design files.
- No extension hook was executed. The configured before/after Git commit hooks are optional and require user approval.
- Every task uses the checklist format, a sequential ID, the required story label where applicable, and an explicit file path.
