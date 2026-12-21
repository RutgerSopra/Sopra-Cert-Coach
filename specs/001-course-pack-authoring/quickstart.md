<!-- AI_DISCLAIMER v1.0 -->
# Quickstart: Validating the Course-Pack Pipeline

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Spec**: [spec.md](./spec.md) | **Contracts**: [contracts/](./contracts/) | **Data model**: [data-model.md](./data-model.md)

This guide describes how to prove the feature works end to end. The tools do not exist yet. Command names are the proposals in [cli-contracts.md](./contracts/cli-contracts.md).

## Prerequisites

- .NET 10 SDK (see [research.md](./research.md), item 1).
- For scenario 3 only: GitHub Copilot CLI, signed in, and the owner's approval for any AI credit cost.
- A local clone of this repository. For scenario 5 only: a GitHub repository with the branch rules from research item 4.

## Scenario 1: A valid minimal pack passes (User Story 1)

1. Create `courses/ai-200/` with one domain, one sub-skill, one study item, and one question that has a valid review record and a blueprint check.
2. Run `packcheck courses/ai-200`.
3. **Expected**: exit code `0` and a summary of one domain, one sub-skill, one study item, and one question.

## Scenario 2: Seeded defects are caught (SC-002)

Make one change at a time to a copy of the pack from scenario 1. Run `packcheck` after each change.

| Change | Expected |
|--------|----------|
| Remove a study item's source link | Fail; names the item |
| Add bundled transcript text without a rights record | Fail; names the item |
| Duplicate a question ID | Fail |
| Tag a question with a domain that is not in the syllabus | Fail; names the question |
| Set the practice-assessment link to a non-official site | Fail |
| Set `requiredSelections` to 2 with one correct option | Fail |
| Delete a sub-skill's only question | Pass with a warning that the sub-skill is empty |

## Scenario 3: Blind AI review (User Story 2, SC-003, SC-004)

1. Write one clear question and one deliberately ambiguous question for the same objective.
2. Run `packreview` on each.
3. **Expected**: the clear question gets a record with result `pass` and exit code `0`. The ambiguous question gets `needs-revision` and exit code `1`, with the reviewer's reasons.
4. Edit the clear question without changing its version, then run `packcheck`.
5. **Expected**: fail, because the content hash no longer matches.
6. Disconnect the network and run `packreview`.
7. **Expected**: exit code `2` and no passing record.

## Scenario 4: Mock composition (User Story 4, SC-005, SC-006)

Use AI-200 ranges (20–25%, 25–30%, 20–25%, 20–25%) with enough questions in every domain. The midpoints total 95%, so they are normalised.

| Mock size | Expected counts | Expected warnings |
|-----------|-----------------|-------------------|
| 1 | DOM-2 gets the question | The other three domains are outside their ranges |
| 10 | DOM-2 gets 3; one tied domain gets 3; the other two get 2 | The domain with 3 is above its 25% limit |
| 40 | DOM-2 gets 12; one tied domain gets 10; the other two get 9 | None |
| 43 | 10 / 13 / 10 / 10 | DOM-2 is above its 30% limit |
| 50 | 12 / 14 / 12 / 12 | None |

"Tied domain" means DOM-1, DOM-3, or DOM-4. The rotation chooses which one, so the test fixes the random source.

Also check: size `0`, `-3`, and `2.5` are rejected; a pack with no questions cannot build a mock; a preview does not change the rotation, but a start does.

## Scenario 5: Merge rules (FR-007, FR-012)

1. Open a pack PR whose `packcheck` fails.
2. **Expected**: the PR cannot be merged, even with an owner approval.
3. Fix the check, get an owner approval, then push one more edit.
4. **Expected**: the approval is dismissed and a new approval is required.
5. Try to push directly to the publishing branch as an administrator.
6. **Expected**: the push is rejected.

## Scenario 6: Pilot (User Story 5)

Follow the pilot steps in the spec for the Container Apps objective. **Expected**: the real question passes the review, the trap draft is sent back, and the PR carries the evidence for the owner.
