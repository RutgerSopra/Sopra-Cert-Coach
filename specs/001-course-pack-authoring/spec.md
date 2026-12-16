<!-- AI_DISCLAIMER v1.0 -->
# Feature Specification: Course-Pack Format and Authoring Pipeline

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Feature Branch**: `001-course-pack-authoring`

**Created**: 2026-12-15

**Status**: Draft

**Input**: Course-pack authoring, AI question creation and review, flag-by-pull-request
flow, and mock weight checking, with the AI-200 Container Apps pilot as acceptance scenario.

## Context

SopraCertCoach delivers each certification course as a content pack. This feature defines
what a pack contains, how contributors author and review content in it, how anyone can flag
a faulty question, and how the app proves that a mock exam fits the provider's published
weights. Learner-facing practice, spaced revisiting, the knowledge indicator, and the
mock-exam screens are separate later features. They consume packs defined here.

Owner decisions:

- Every pack declares an assumed starting level and a target level.
- The AI-200 pack starts at level B and targets level C.
  - Level B: the learner can deploy to Azure but struggles to troubleshoot.
  - Level C: Microsoft's published audience profile.
- AI-200 lessons use C#, with a short "reading the Python equivalent" note for each SDK
  topic.
- AI authors original questions; a separate, blind AI session reviews each question.
  A repository owner approves the pull request's process.
- A pack may link to the provider's free official practice assessment, link only.
- Mock domain counts use published ranges where available and estimated shares where
  they are not. A domain outside its range, or short of questions, gets a warning.
  The mock runs except in the cases specified in FR-016.
- The pilot is judged on the authoring process only.

## Clarifications

### Session 2026-12-16

- Q: How can a study item provide a transcript? A: It may link to the source or include
  the text in the pack. Only bundled text needs a record of the right to redistribute it.
- Q: When is the whole exam blueprint rechecked? A: On pack creation, a pack metadata
  change, a known provider update, or a pack PR with a missing or stale check date.
  A question-only PR still checks the question's objective and technical answer.
- Q: Does omitting a recommended study method block a lesson PR? A: No, including for
  the pilot. Its existing worked incident and practice question are still required.
- Q: Who writes and reviews questions? A: AI authors each question and one separate AI
  session reviews it blind against official sources. An owner approves the PR process,
  not each question. A missing or failed AI review blocks merge.
- Q: What question formats are supported? A: All questions are multiple choice, with
  one or more correct options. One correct answer out of four is common, not mandatory.
- Q: Can an installed pack without a blueprint check date be used? A: Yes, with a
  warning. A PR changing that pack must add the date and verify the information.
- Q: How is a mock composed when the provider publishes no domain weights? A: Balance
  target counts as evenly as possible across domains, warn about shortfalls, and label
  the balance as a product choice rather than an official weighting.
- Q: What happens when a domain is short of questions? A: Fill the shortfall from other
  domains where possible, without repeating questions, and warn about the changed balance.
- Q: How are equal claims to an extra question resolved? A: Rotate the domain receiving
  the extra question between mocks rather than always selecting the same domain.
- Q: When are provider updates discovered? A: Check the official source for changes on
  each course-pack PR; do not run a separate scheduled check.
- Q: How is the independent AI review run and trusted? A: A local authoring tool runs
  the blind review and records its result. The PR checks the record; it is evidence of
  the process, not proof that the review was blind or correct.
- Q: What if a provider publishes weights for only some domains? A: Use the published
  weights and distribute the remaining share across the other domains.
- Q: Which values represent published ranges when weights are partial? A: Use their
  midpoints and divide the remaining percentage equally across unweighted domains.
- Q: When does mock tie rotation advance? A: When a mock starts, not on preview. The
  app saves the rotation locally so it continues after a restart.
- Q: How are replacement questions divided among domains with spare questions? A:
  Proportionally to their original target counts.
- Q: How are replacements allocated when every spare domain has a zero target? A:
  Divide them evenly among those domains and rotate any ties.
- Q: What if published range midpoints exceed 100% in a partially weighted pack? A:
  Do not build that mock; explain why the midpoint method cannot distribute the remainder.
- Q: What if the official study guide is unreachable during a question-only PR? A:
  Block the PR until it can be checked, even if the last full check is recent.
- Q: What happens when a mock size is zero, negative, or fractional? A: Reject it and
  show a clear message so the learner can correct it.
- Q: Is tie rotation shared between courses? A: No. Each course has its own saved
  rotation, which starting a mock in another course does not change.
- Q: How are fractional domain targets converted to whole questions? A: Round down,
  then assign remaining questions to the largest fractional parts, rotating ties.
- Q: In what order are tied domains rotated? A: Randomize each course's domain order
  for a rotation cycle, then reshuffle for the next cycle.
- Q: Does a mock keep its previewed counts when it starts? A: Yes, if its settings and
  course content have not changed. Only starting it advances the rotation.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Author a course pack (Priority: P1)

A contributor creates a pack for a certification. The contributor records:
- the provider's published syllabus: domains, sub-skills, and weight ranges;
- the exam facts, with the date they were checked against the official page;
- the assumed starting level, the target level, and the content language;
- study items with source links and attribution, optional video links, and optional
  transcripts (linked or bundled);
- AI-authored original multiple-choice practice questions, each tagged with one domain
  and sub-skill.

The contributor then submits the pack through a pull request.

**Why this priority**: every other capability depends on a well-defined pack. Without it,
no course exists.

**Independent Test**: declare the AI-200 blueprint, populate one domain with one study
item and one reviewed question, and attach the source comparison. The checks pass.
Then remove the study item's source link; the checks fail and name the item.

**Acceptance Scenarios**:

1. **Given** a pack with all required metadata, **When** the pack checks run, **Then** they
   pass and report the count of domains, sub-skills, study items, and questions per domain.
2. **Given** a study item without a source link or attribution, **When** the checks run,
   **Then** they fail and name the item and the missing field.
3. **Given** an otherwise valid study item that only links to a video or its transcript,
   **When** the checks run, **Then** they accept the attributed link without a separate
   rights record.
4. **Given** a question tagged with a domain or sub-skill not in the pack's syllabus,
   **When** the checks run, **Then** they fail and name the question ID.
5. **Given** a sub-skill with zero study items or questions, **When** the checks run,
   **Then** they pass and list it as empty, without error.
6. **Given** a pack PR with no blueprint check date, or one older than six months,
   **When** the contributor submits it, **Then** it cannot merge until the full source
   comparison is renewed. An already installed pack only warns; it stays usable offline.
7. **Given** an otherwise valid study item that bundles transcript text, **When** the
   checks run, **Then** they pass if the FR-003 rights record is present. Otherwise they
   fail and name the item, even if it also links to the video.
8. **Given** a pack PR that changes a domain range, **When** the AI-assisted comparison
   finds that it differs from the provider's current range, **Then** the PR is blocked
   until the pack and its evidence agree with the official source.
9. **Given** a pack PR and an official source that differs from the recorded evidence,
   **When** the PR is checked, **Then** the full blueprint comparison must be renewed
   before merge. The learner app does not check the source.
10. **Given** a question-only pack PR with a recent full check, **When** its official
    study guide is unreachable, **Then** the PR is blocked and the failure is reported.

---

### User Story 2 - AI question authoring and review (Priority: P1)

1. A contributor uses AI to draft an original multiple-choice question, its answer set
   and explanation. The PR identifies its ID and version, published objective and
   technical source. Editing an existing question creates a new version.
2. The contributor runs a local authoring tool that starts a fresh, separate AI review
   session. It receives the question, options, number of answers to select, claimed
   objective and source references, but not the answer key, explanation or authoring
   conversation. It checks the current official objective, solves the question, challenges
   the answer set, and cites the technical source passages supporting its conclusion.
   The contributor attaches the resulting record to the PR.
3. The required PR check compares the reviewer's complete answer set with the key and
   checks the record against the exact submitted question version. A missing, incomplete,
   failed or outdated review blocks merge.
4. Once checks pass, a repository owner approves the PR's process and evidence, including
   any blueprint comparison due. The owner need not review each question's correctness.
   Owner approval does not override a missing or failed check.

**Why this priority**: question quality is the main risk to learners. This gate is the
owner's chosen safeguard.

**Independent Test**: submit one clear question and one deliberately ambiguous one. The
clear question passes. The ambiguous one is sent back for revision.

**Acceptance Scenarios**:

1. **Given** a new question with one passing independent review, **When** the pull request
   is checked, **Then** it is ready for owner process approval, not automatically merged.
2. **Given** a question where the reviewer selects a different answer set, **When** it is
   checked, **Then** it is marked "needs revision" and the reviewer's reasons are shown.
3. **Given** a reviewer can defend a different answer set, **When** it is checked,
   **Then** the question is marked "needs revision" even if its chosen set matches the key.
4. **Given** a review record without a cited source passage, **When** it is checked,
   **Then** the record is invalid.
5. **Given** a changed question, meaning a new version, **When** it is checked, **Then** it
   needs a fresh review record for the new version. A record for the old version does not
   count.
6. **Given** a question in the PR, **When** the owner inspects the process evidence,
   **Then** the AI review record is available next to that question.
7. **Given** no valid passing review for the current version, **When** the PR check runs,
   **Then** it identifies the question and blocks merge, even with owner approval.
8. **Given** a passing review, **When** the question or its evidence changes, **Then**
   the changed question needs a fresh review and the PR needs fresh owner approval.
9. **Given** a question with a technically correct answer but the wrong published
   objective, **When** the reviewer identifies the mismatch, **Then** the question
   needs revision; a matching answer alone cannot pass it.
10. **Given** a question requiring two choices, **When** the reviewer selects only one
    of the two keyed answers, **Then** the answer sets do not match and the review fails.
11. **Given** a multiple-choice question, **When** its required selection count conflicts
    with its answer key or a keyed answer is not an option, **Then** the pack check fails.
12. **Given** a new or changed question, **When** the contributor runs the local review
    tool, **Then** it starts a separate review without the answer key, explanation or
    authoring conversation and produces a record for that question version.
13. **Given** the local review cannot complete, **When** the tool reports the failure,
    **Then** it does not produce a passing record and the PR cannot merge.

---

### User Story 3 - Flag a question through a pull request (Priority: P2)

Any developer who thinks a question is wrong opens a pull request or an issue. It names
the course, the question ID and version, and the problem. Proposing a fix is optional. A
repository owner resolves the flag in one of three ways:
- approve a correction, which creates a new version that needs a new review record;
- remove the question;
- close the flag with a written explanation.

**Why this priority**: it keeps content correct over time. It depends on Stories 1 and 2.

**Independent Test**: open a flag against a pilot question, then resolve it each of the
three ways. Each outcome is recorded against the question.

**Acceptance Scenarios**:

1. **Given** a flag missing the course, question ID, or version, **When** it is submitted,
   **Then** the contributor is told which field is missing.
2. **Given** a flag with a proposed fix, **When** an owner approves it, **Then** the
   question gets a new version and must pass the independent AI review again.
3. **Given** a flag, **When** an owner closes it without a change, **Then** an explanation
   is required.
4. **Given** a flag, **When** an owner removes the question, **Then** the question no
   longer appears in the pack. The removal and the reason are recorded.

---

### User Story 4 - Verify mock exam composition against official weights (Priority: P2)

For a requested mock size, the system works out the question count for each domain from
the pack's published weight ranges. When every domain has a published range, it uses the
whole numbers closest to the normalised range midpoints. With partial weights, it uses
the published midpoints and shares the remainder among unweighted domains. With no
published weights, it balances the domains. It checks available questions and compares
each weighted domain's actual share with its range. It reports domains that are outside
their ranges or short of questions. The mock may still run unless FR-016 prohibits it.

**Why this priority**: it keeps mocks honest about how closely they match the real exam.
It needs only the pack, not the mock-exam screens.

**Independent Test**: for AI-200, ask for mocks of 1, 10, 40 and 50 questions, and check
the per-domain counts and warnings against values worked out by hand.

**Acceptance Scenarios**:

1. **Given** AI-200 with enough questions and a mock of 40, **When** the composition is
   computed, **Then** each domain's count falls inside its published range and the counts
   add up to 40.
2. **Given** a mock of 10, **When** a domain cannot fall inside its range after rounding,
   **Then** that domain is named in a warning and the composition is still produced.
3. **Given** a domain with fewer available questions than its computed count, **When** the
   composition is computed, **Then** the shortfall is named in a warning, the available
   questions are used, and spare questions from other domains fill it without repetition.
4. **Given** a pack with zero questions in total, **When** a composition is requested,
   **Then** no mock can be built and the reason is given.
5. **Given** a provider that publishes no weights, **When** a composition is requested,
   **Then** target counts are balanced as evenly as possible across domains, sum to the
   requested size, and are labelled as a product choice rather than official weights.
   Any short domain is named in a warning.
6. **Given** AI-200's published ranges and enough questions, **When** a 43-question mock
   is built, **Then** it runs with a warning naming each out-of-range domain. Three
   domains capped at 25% can hold at most 10 questions each and the domain capped at
   30% at most 12: only 42 slots fit within all four caps.
7. **Given** fewer total questions than requested, **When** a composition is computed,
   **Then** each available question is used at most once and the resulting shortfall is
   reported. The mock contains fewer questions than requested.
8. **Given** two equally weighted domains with sufficient questions and a one-question
   mock, **When** consecutive mocks start, **Then** the extra question rotates between
   those domains, including across an app restart. Previews do not advance rotation.
9. **Given** a provider that publishes weights for only some domains, **When** a mock is
   composed, **Then** published ranges are used for those domains and the remaining
   share is distributed across the others. Estimated shares are not labelled official.
10. **Given** one domain weighted 20-25% and two unweighted domains, **When** a
    40-question mock is composed with enough questions, **Then** the weighted domain's
    target is 9 questions and the remaining targets are 15 and 16.
11. **Given** two domains with spare questions and original targets of 8 and 4, **When**
    6 replacement questions are allocated, **Then** they receive 4 and 2 respectively.
12. **Given** a one-question mock whose selected domain is empty and two other domains
    with zero targets have spare questions, **When** the mock starts, **Then** it uses a
    question from one of those domains and rotates the choice on the next such mock.
13. **Given** a partially weighted pack whose published midpoints total over 100%,
    **When** a mock is requested, **Then** no mock is built and the reason is explained.
14. **Given** a mock size of zero, a negative number, or a fraction, **When** the learner
    requests a mock, **Then** it is rejected with a clear correction message.
15. **Given** two installed courses, **When** a mock starts in one course, **Then** the
    other course's tie rotation is unchanged.
16. **Given** fractional targets of 2.2, 1.5, and 1.3 questions, **When** 5 whole
    questions are allocated, **Then** the target counts are 2, 2, and 1.
17. **Given** a fresh rotation cycle and three domains that remain tied and eligible for
    successive one-question mocks, **When** three such mocks start, **Then** each domain
    receives the extra question once before the next cycle is randomized.
18. **Given** a previewed mock whose settings and course content are unchanged, **When**
    the learner starts it, **Then** its domain counts match the preview.

---

### User Story 5 - AI-200 Container Apps pilot (Priority: P3)

The AI-200 pack contains one pilot lesson for the published objective "Monitor and
troubleshoot solutions on AKS and Container Apps by inspecting logs, events, and
end-to-end connectivity". The lesson has:
- a worked incident, explained in full: symptom, then the logs and events, then the
  distinguishing clue, then the cause, then the fix;
- a second, different incident with a pick-the-cause question, whose feedback explains
  which clue separates the right cause from the others;
- a deliberately ambiguous trap draft, which goes through the independent AI review.

**Why this priority**: it proves the pipeline from start to finish with real content.

**Independent Test**: the pilot pull request shows the real question passing the AI
review and the owner approving the process, with sources cited; the trap is sent back.

**Acceptance Scenarios**:

1. **Given** the pilot pull request, **When** it is reviewed, **Then** the worked incident
   and the practice question both cite Microsoft Learn sources with attribution.
2. **Given** the trap draft, **When** the independent AI review runs, **Then** it is marked
   "needs revision".
3. **Given** the real practice question, **When** the AI review runs, **Then** it passes,
   and a repository owner approves the PR process.
4. **Given** the lesson, **When** a learner reads an SDK example, **Then** the C# code has a
   short "reading the Python equivalent" note.

### Edge Cases

- A pack has published ranges for every domain, but their midpoints do not add up to
  100%. The midpoints are normalised, and the pack checks report it.
- Published range midpoints exceed 100% in a partially weighted pack. The remaining
  share cannot be distributed; the mock is not built and the reason is explained.
- A mock of size 1. A single domain gets the question, and every other domain is named as
  outside its range.
- The same question ID appears twice in a pack. The checks fail.
- An official page is unreachable when a source check is due. The contributor reports
  what could not be verified and leaves the PR open; the last verified values and date
  are not replaced by an AI guess. An unreachable page is not evidence that the
  provider publishes no weights.
- A question's cited source URL is unreachable during authoring. The review record is
  invalid until a working source is cited. The app itself never checks links.
- Two packs share a domain code, such as DOM-1. Codes are scoped to their pack, so there is
  no conflict.
- A practice-assessment link points to a non-official site. The checks reject it, because
  only the provider's own official practice-assessment links are allowed.

## Requirements *(mandatory)*

### Functional Requirements

**Pack content**

- **FR-001**: A pack MUST record:
  - the course ID, title, and provider;
  - the exam code;
  - the content language;
  - the assumed starting level and target level, with a short description of each;
  - the syllabus: domains, sub-skills, and each published weight range, with an explicit
    indication for each domain whose weight the provider does not publish;
  - the exam facts: duration, pass reference, and score range, if published;
  - the date the syllabus and facts were last checked against the official source
    (required for a pack PR; see FR-009 for an installed pack without a date);
  - the official source URL.
- **FR-002**: Each study item MUST have at least one source link and an attribution, and
  MUST belong to one sub-skill.
- **FR-003**: A video MUST be stored as a link. A study item MAY point to a transcript on
  the video page or link to it separately. The source link and attribution in FR-002
  suffice for either. If the pack bundles transcript text, it MUST record the right to
  redistribute it as required by [Principle III](../../.specify/memory/constitution.md#iii-courses-as-content-packs).
- **FR-004**: Each question MUST be AI-authored and multiple choice, and have:
  - a stable ID and a version number;
  - one domain and one sub-skill;
  - at least two distinct answer options, one or more keyed correct options, and the
    required number of choices stated to the learner;
  - an explanation;
  - at least one cited source.
  The required number MUST equal the number of keyed options, and every keyed option
  MUST exist in the options. Four options with one correct answer are common, not
  required. Scoring rules are defined by a later learner-facing feature.
- **FR-005**: A pack MAY have one link to the provider's official free practice
  assessment, and nothing else from it.
- **FR-006**: A pack MAY state a per-course value for a learning-rule parameter defined by
  a later feature spec. Where it doesn't, that feature's default applies.

**Pack checks**

- **FR-007**: Automated pack checks MUST run on every pull request that changes a pack.
  The branch used to publish packs MUST require a PR and a successful check on its
  current changes. A direct push, a missing check or an owner's approval alone MUST NOT
  bypass the gate.
- **FR-008**: The pack checks MUST fail on:
  - missing required fields, except the blueprint check date when checking an installed
    pack as described in FR-009;
  - a duplicate question ID within a pack;
  - a question tagged outside the pack's syllabus;
  - a bundled transcript missing the rights record required by FR-003;
  - a practice-assessment link that is not the provider's official one.
- **FR-009**: The pack checks MUST warn, without failing, about:
  - empty sub-skills;
  - missing or stale blueprint check dates when inspecting an installed pack (the
    authoring rule for an open pack PR is FR-021);
  - weight midpoints that do not add up to 100% when every domain has a published range.

**AI review and flagging**

- **FR-010**: Each new or changed question MUST have one passing record from an AI review
  session started by a contributor-run local tool and separate from authoring, for its
  exact content and version, before PR process
  approval. A question edit without a version change MUST fail the PR check. A missing,
  invalid, failed or superseded record blocks merge. The record states:
  - the review session reference (not a credential or chat transcript);
  - the official guide URL and objective, and whether the question tests that objective;
  - the reviewer's complete chosen answer set, picked without the answer key;
  - the strongest alternative answer set it argued for, and whether it holds up;
  - the cited source passage;
  - the question ID and version reviewed.
- **FR-011**: A question version MUST be marked "needs revision" when the reviewer:
  - picks a different answer set;
  - finds the official objective does not match the scenario;
  - finds a defensible alternative; or
  - cites no source.
- **FR-012**: At least one repository owner MUST approve the PR's review process after
  all required checks pass. The owner need not assess each question's correctness.
  An edit to a question or its review evidence invalidates prior owner approval.
- **FR-013**: A flag MUST name the course, the question ID and version, and the problem. A
  repository owner MUST resolve it in one of three ways, and the outcome MUST be recorded
  against the question:
  - a correction, which creates a new version;
  - removal, with a reason;
  - closure, with an explanation.
- **FR-014**: Neither the learner app nor the pack checks may generate questions with AI.
  AI is used only by contributors while authoring.

**Mock composition**

- **FR-015**: A requested mock size MUST be a whole number of at least one. Invalid
  sizes MUST be rejected with a clear correction message. Where all domain weights are
  published, mock composition MUST calculate fractional per-domain targets using the
  normalised midpoints of the published ranges. For all weight modes, it MUST round each
  target down and assign remaining questions to the largest fractional parts so the
  target counts add up to the requested size. When domains are equally entitled
  to an extra question, the recipient MUST rotate between mocks. The app MUST keep a
  separate rotation per course and advance and save it locally when a mock starts;
  starting a mock in one course MUST NOT change another course's rotation. Each cycle
  MUST use a randomized order of that course's domains, skip ineligible domains, and
  reshuffle when the cycle ends. Previews MUST NOT advance it and it MUST survive app
  restarts. If settings and course content are unchanged, a started mock MUST use the
  previewed counts. Each time a mock is assembled, the app MUST compare the actual count
  in each domain divided by the total actually selected against both inclusive
  published bounds where the domain has a published range.
  This calculation uses the verified pack values, not AI or a live provider lookup.
- **FR-016**: Mock composition MUST name every domain that is outside its published range
  or short of questions, and MUST warn when a shortfall changes the target balance. It
  MUST fill domain shortfalls from other domains where possible without repeating
  questions, in proportion to the original target counts of the domains with spare
  questions. It MUST use the FR-015 rounding and tie rotation for replacements and
  repeat allocation when a domain runs out of spare questions. When all remaining
  spare domains have zero original targets, it MUST allocate replacements evenly among
  them and rotate ties. If the total bank is too small, it MUST report the remaining
  shortfall and produce a shorter composition. It MUST still produce a composition
  unless the pack has no questions at all or the partially weighted midpoint
  calculation is impossible as specified in FR-017.
- **FR-017**: Where a provider publishes no weights, the pack MUST record them as
  unpublished. The system MUST NOT present invented weights as official. Mock target
  counts MUST be balanced as evenly as possible across domains, rotating equally
  entitled domains between mocks, and labelled as a product choice, not a provider
  weighting; short domains MUST be named in warnings. Where weights are published for
  only some domains and their midpoints total no more than 100%, the system MUST use
  those midpoints and divide the remaining percentage equally among domains without
  published weights, without presenting the estimated shares as official. Rounding
  and tie rotation still apply. If the published midpoints total more than 100%, the
  system MUST NOT build the mock and MUST explain why.

**Pack loading and progress**

- **FR-018**: The learner app MUST load every valid pack that is installed. An installed
  pack with only a missing or stale blueprint check date MUST remain usable and show a
  warning. A pack that fails its checks MUST be rejected, with a reason shown on the
  diagnostics screen.
- **FR-019**: Learner progress MUST be kept separately for each course.
- **FR-020**: When an installed pack is updated, learner progress MUST be preserved as
  follows:
  - **Removed questions**: excluded from future sessions; past answers stay in history but
    stop counting toward indicators.
  - **Changed questions (a new version)**: past answers stay in history but are not
    reused for the new version's spaced revisiting; the new version starts fresh.
  - **Unchanged questions**: progress carries over.

**Official-source verification during authoring**

- **FR-021**: The contributor MUST use AI to compare the pack's domains, objectives,
  published weight ranges and exam facts against the current official study guide and,
  where necessary, the provider's exam or scoring page. On each course-pack PR, check
  the official source against the recorded evidence for possible provider changes;
  if the source cannot be checked, block the PR and report the failure, even when the
  previous full check is recent. No separate scheduled check is required. Do the full
  comparison before merge on pack
  creation, a change to pack-level metadata, discovery of a provider revision, or any
  pack PR with a missing check date or one older than six months. Otherwise a
  question-only change uses FR-010 without repeating the whole comparison.
- **FR-022**: The PR MUST carry the comparison when due: official URL and section,
  provider revision or effective date if published, date checked, and official versus
  pack value for each field or range. Mark information the provider does not publish as
  unpublished. The required PR check verifies the record is complete and its values
  match the pack. The owner approves the process and checks the evidence is present;
  individual source verification by the owner is not required. Missing evidence, an
  unresolved discrepancy or an unverifiable source
  blocks merge. A mock that cannot
  *achieve* a correctly recorded range is a composition warning, not a source discrepancy.

### Key Entities

- **Course Pack**: one certification course. Holds the provider, exam code, language,
  starting and target levels, the syllabus, the exam facts with their check date, the
  official links, and optional per-course rule values.
- **Domain / Sub-skill**: the provider's published syllabus. A domain has a weight range.
  A sub-skill belongs to one domain.
- **Study Item**: a lesson, explanation, or worked incident. Has a sub-skill, source links
  with attribution, optional video or transcript links, and optional bundled transcript
  text (FR-003).
- **Question (versioned)**: has a stable ID, a version, a domain and sub-skill, options,
  required selection count, keyed answer set, an explanation, and sources.
- **AI Review Record**: one reviewer's blind answer set, its challenge result, and its source
  citation, for one question version.
- **Flag**: a challenge to one question version, with an outcome (corrected, removed, or
  closed) and an explanation.
- **Mock Composition**: per-domain counts for a requested size, with warnings.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A contributor can create a valid pack with one populated domain, one study
  item and one question, using only the authoring guide, in under 60 minutes.
- **SC-002**: The pack checks catch 100% of the seeded defects in a test pack: missing
  source, bundled transcript missing its rights record, duplicate ID, out-of-syllabus
  tag, and non-official practice link.
- **SC-003**: In the pilot, the deliberately ambiguous trap question is sent back for
  revision by the independent AI review.
- **SC-004**: In the pilot, the real question passes independent AI review and the
  repository owner approves the PR process, with sources cited.
- **SC-005**: With enough content, a 40-question AI-200 mock fits all four published
  ranges; at 43 questions the report names every range it cannot meet.
- **SC-006**: For a weighted mock, target counts add up to the requested size; actual
  counts add up to the number selected. Every out-of-range or short domain is named.
- **SC-007**: A flag can be resolved each of the three ways, and every outcome is
  traceable from the question's history.
- **SC-008**: Updating a pack never loses learner history for unchanged questions.

These criteria measure capability only. No learning-effectiveness targets are set.

## Assumptions

- Contributors are developers with access to GitHub Copilot or another AI assistant,
  and run authoring and the local independent-review tool. Any cost requires the
  owner's prior approval.
  - The pull request stores the review record as evidence.
  - PR checks verify a complete, passing record for the current version. They do not
    re-run AI or prove the locally generated record is genuine, the session was blind,
    or its findings correct. The owner checks process evidence.
- The authoring and review sessions may use the same model but do not share conversation
  history, the answer key or the explanation with the blind reviewer.
- Packs are authored in this repository, under a dedicated folder per course, and are
  shipped with the app.
- Reference for the pilot: [Microsoft's AI-200 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200),
  checked 2026-12-16 (guide updated 2026-11-30). In guide order, the four ranges are
  20-25%, 25-30%, 20-25% and 20-25%; the published passing score is 700. This reference
  does not replace the pack's own dated check under FR-021.
- The audience-profile language for AI-200 is Python. The pack still uses C#, by the
  owner's decision, with Python-reading notes.
- The contributor checks the Microsoft Learn terms for each source page and records the
  check in the attribution, except for videos or transcripts referenced only by link
  (FR-003).
- GH-600 and other packs are out of scope for this feature. The format must support them
  without changes to the app.

### Study guides and learning methods

The [UNC Learning Center's general study guide](https://learningcenter.unc.edu/tips-and-tools/studying-101-study-smarter-not-harder/)
informs **how to practise**, not what Microsoft examines or which Azure answer is
correct. Authors may use its self-testing, explanation and spaced-practice advice when
writing original activities. For example, after a worked Container Apps incident:

- Give the learner different logs and invite a diagnosis before revealing the cause.
- Invite them to explain which clue rules out the strongest alternative, then compare
  their reasoning with the feedback. Only the selected cause needs to be scored.
- Offer a short variation they can try later without looking back at the worked example.

These are authoring suggestions, not additional acceptance criteria for any lesson,
including the pilot. No review fails solely for omitting them. This feature does not
schedule reminders, prescribe an interval, or claim a measured improvement in exam results.
