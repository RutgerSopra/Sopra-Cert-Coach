<!-- AI_DISCLAIMER v1.0 -->
# Feature Specification: Course-Pack Format and Authoring Pipeline

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Feature Branch**: `001-course-pack-authoring`

**Created**: 2026-12-15

**Status**: Draft

**Input**: User description: "Course-pack format and authoring pipeline: pack structure with
declared starting level, two-reviewer AI gate, flag-by-pull-request flow, and mock weight
check, with the AI-200 Container Apps pilot as acceptance scenario."

## Context

SopraCertCoach delivers each certification course as a content pack. This feature defines
what a pack contains, how contributors author and review content in it, how anyone can flag
a faulty question, and how the app proves that a mock exam fits the provider's published
weights. Learner-facing practice, spaced revisiting, the knowledge indicator, and the
mock-exam screens are separate later features. They consume packs defined here.

Decisions from the owner's brainstorm on 2026-12-15:

- Every pack declares an assumed starting level and a target level.
- The AI-200 pack starts at level B and targets level C.
  - Level B: the learner can deploy to Azure but struggles to troubleshoot.
  - Level C: Microsoft's published audience profile.
- AI-200 lessons use C#, with a short "reading the Python equivalent" note for each SDK
  topic.
- Two independent AI reviewers check each question while it is being authored. A person
  approves it in a pull request.
- A pack may link to the provider's free official practice assessment, link only.
- Mock domain counts use the whole numbers closest to the midpoints of the published
  ranges. A domain that falls outside its range, or is short of questions, gets a warning
  and the mock still runs.
- The pilot is judged on the authoring process only.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Author a course pack (Priority: P1)

A contributor creates a pack for a certification. The contributor records:
- the provider's published syllabus: domains, sub-skills, and weight ranges;
- the exam facts, with the date they were checked against the official page;
- the assumed starting level, the target level, and the content language;
- study items with source links and attribution, and linked videos;
- original practice questions, each tagged with one domain and sub-skill.

The contributor then submits the pack through a pull request.

**Why this priority**: every other capability depends on a well-defined pack. Without it,
no course exists.

**Independent Test**: create a minimal AI-200 pack containing one domain, one study item
and one question. Run the pack checks. They pass. Then remove the source link from the
study item; the checks fail and name the item.

**Acceptance Scenarios**:

1. **Given** a pack with all required metadata, **When** the pack checks run, **Then** they
   pass and report the count of domains, sub-skills, study items, and questions per domain.
2. **Given** a study item without a source link or attribution, **When** the checks run,
   **Then** they fail and name the item and the missing field.
3. **Given** a transcript without a recorded licence or permission, **When** the checks run,
   **Then** they fail and say that only a link is allowed.
4. **Given** a question tagged with a domain or sub-skill not in the pack's syllabus,
   **When** the checks run, **Then** they fail and name the question ID.
5. **Given** a sub-skill with zero study items or questions, **When** the checks run,
   **Then** they pass and list it as empty, without error.
6. **Given** domain weight ranges missing the date they were checked, **When** the checks
   run, **Then** they warn but do not fail.

---

### User Story 2 - Two-reviewer AI check before human review (Priority: P1)

Before a new or changed question is accepted for human review, the contributor runs two
independent AI reviewers. Each reviewer:
- receives the question without the answer key;
- picks an answer;
- argues for the strongest alternative option;
- cites the source passage that supports its pick.

The pull request carries a review record for each reviewer. A question passes only when
both reviewers pick the intended answer, neither can defend another option, and both cite
a supporting passage. A repository owner then approves or rejects the pull request.

**Why this priority**: question quality is the main risk to learners. This gate is the
owner's chosen safeguard.

**Independent Test**: submit one clear question and one deliberately ambiguous one. The
clear question passes. The ambiguous one is sent back for revision.

**Acceptance Scenarios**:

1. **Given** a new question with two passing review records, **When** the pull request is
   checked, **Then** the question is marked ready for human review.
2. **Given** a question where one reviewer picks a different answer, **When** it is
   checked, **Then** it is marked "needs revision" and both reasons are shown.
3. **Given** a question where a reviewer defends a second option, **When** it is checked,
   **Then** it is marked "needs revision" even if both reviewers chose the intended answer.
4. **Given** a review record without a cited source passage, **When** it is checked,
   **Then** the record is invalid.
5. **Given** a changed question, meaning a new version, **When** it is checked, **Then** it
   needs fresh review records for the new version. Records for the old version do not
   count.
6. **Given** any question, **When** the human reviewer opens the pull request, **Then**
   the reviewer can see both AI review records next to the question.

---

### User Story 3 - Flag a question through a pull request (Priority: P2)

Any developer who thinks a question is wrong opens a pull request or an issue. It names
the course, the question ID and version, and the problem. Proposing a fix is optional. A
repository owner resolves the flag in one of three ways:
- approve a correction, which creates a new version that needs new review records;
- remove the question;
- close the flag with a written explanation.

**Why this priority**: it keeps content correct over time. It depends on Stories 1 and 2.

**Independent Test**: open a flag against a pilot question, then resolve it each of the
three ways. Each outcome is recorded against the question.

**Acceptance Scenarios**:

1. **Given** a flag missing the course, question ID, or version, **When** it is submitted,
   **Then** the contributor is told which field is missing.
2. **Given** a flag with a proposed fix, **When** an owner approves it, **Then** the
   question gets a new version and must pass the two-reviewer check again.
3. **Given** a flag, **When** an owner closes it without a change, **Then** an explanation
   is required.
4. **Given** a flag, **When** an owner removes the question, **Then** the question no
   longer appears in the pack. The removal and the reason are recorded.

---

### User Story 4 - Verify mock exam composition against official weights (Priority: P2)

For a requested mock size, the system works out the question count for each domain from
the pack's published weight ranges. It uses the whole numbers closest to the range
midpoints, normalised so they add up to the requested size. It checks each domain's share
against its range and against the questions available. It reports every domain that is
outside its range or short of questions. The mock may still run.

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
   composition is computed, **Then** the shortfall is named in a warning and the
   available questions are used.
4. **Given** a pack with zero questions in total, **When** a composition is requested,
   **Then** no mock can be built and the reason is given.
5. **Given** a provider that publishes no weights, **When** a composition is requested,
   **Then** no weights are invented. Domains are shown as unweighted, with a warning.

---

### User Story 5 - AI-200 Container Apps pilot (Priority: P3)

The AI-200 pack contains one pilot lesson for the published objective "Monitor and
troubleshoot solutions on AKS and Container Apps by inspecting logs, events, and
end-to-end connectivity". The lesson has:
- a worked incident, explained in full: symptom, then the logs and events, then the
  distinguishing clue, then the cause, then the fix;
- a second, different incident with a pick-the-cause question, whose feedback explains
  which clue separates the right cause from the others;
- a deliberately ambiguous trap draft, which goes through the two-reviewer check.

**Why this priority**: it proves the pipeline from start to finish with real content.

**Independent Test**: the pilot pull request shows the real question passing both AI
reviewers and the human review with sources cited, and the trap draft being sent back.

**Acceptance Scenarios**:

1. **Given** the pilot pull request, **When** it is reviewed, **Then** the worked incident
   and the practice question both cite Microsoft Learn sources with attribution.
2. **Given** the trap draft, **When** the two-reviewer check runs, **Then** it is marked
   "needs revision".
3. **Given** the real practice question, **When** the two-reviewer check runs, **Then** it
   passes, and a repository owner approves it.
4. **Given** the lesson, **When** a learner reads an SDK example, **Then** the C# code has a
   short "reading the Python equivalent" note.

### Edge Cases

- A pack declares weight ranges whose midpoints do not add up to 100%. The midpoints are
  normalised, and the pack checks report it.
- A mock of size 1. A single domain gets the question, and every other domain is named as
  outside its range.
- The same question ID appears twice in a pack. The checks fail.
- An exam-facts check date is more than 6 months old. The checks warn that the facts may be
  stale.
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
  - the syllabus: domains, sub-skills, and published weight ranges;
  - the exam facts: duration, pass reference, and score range, if published;
  - the date the syllabus and facts were last checked against the official source;
  - the official source URL.
- **FR-002**: Each study item MUST have at least one source link and an attribution, and
  MUST belong to one sub-skill.
- **FR-003**: A video MUST be stored as a link. A transcript MAY be included only with a
  recorded licence or permission.
- **FR-004**: Each question MUST have:
  - a stable ID and a version number;
  - one domain and one sub-skill;
  - one or more scorable components;
  - the correct answer for each component;
  - an explanation;
  - at least one cited source.
- **FR-005**: A pack MAY have one link to the provider's official free practice
  assessment, and nothing else from it.
- **FR-006**: A pack MAY state a per-course value for a learning-rule parameter defined by
  a later feature spec. Where it doesn't, that feature's default applies.

**Pack checks**

- **FR-007**: Automated pack checks MUST run on every pull request that changes a pack.
  The pull request cannot be merged while a check fails.
- **FR-008**: The pack checks MUST fail on:
  - missing required fields;
  - a duplicate question ID within a pack;
  - a question tagged outside the pack's syllabus;
  - an unlicensed transcript;
  - a practice-assessment link that is not the provider's official one.
- **FR-009**: The pack checks MUST warn, without failing, about:
  - empty sub-skills;
  - stale check dates (older than 6 months);
  - weight midpoints that do not add up to 100%.

**AI review and flagging**

- **FR-010**: Each new question version MUST have two AI review records before human
  review. Each record states:
  - the reviewer's chosen answer, picked without the answer key;
  - the strongest alternative it argued for, and whether that alternative holds up;
  - the cited source passage;
  - the question ID and version reviewed.
- **FR-011**: A question version MUST be marked "needs revision" when either reviewer:
  - picks a different answer;
  - finds a defensible alternative; or
  - cites no source.
- **FR-012**: A question version MUST NOT be merged without approval from at least one
  repository owner.
- **FR-013**: A flag MUST name the course, the question ID and version, and the problem. A
  repository owner MUST resolve it in one of three ways, and the outcome MUST be recorded
  against the question:
  - a correction, which creates a new version;
  - removal, with a reason;
  - closure, with an explanation.
- **FR-014**: Neither the learner app nor the pack checks may generate questions with AI.
  AI is used only by contributors while authoring.

**Mock composition**

- **FR-015**: Mock composition MUST work out per-domain counts using the whole numbers
  closest to the normalised midpoints of the published ranges, adding up to the requested
  size.
- **FR-016**: Mock composition MUST name every domain that is outside its published range
  or short of questions, and MUST still produce the composition, unless the pack has no
  questions at all.
- **FR-017**: Where a provider publishes no weights, the system MUST NOT invent any.

**Pack loading and progress**

- **FR-018**: The learner app MUST load every valid pack that is installed. A pack that
  fails its checks MUST be rejected, with a reason shown on the diagnostics screen.
- **FR-019**: Learner progress MUST be kept separately for each course.
- **FR-020**: When an installed pack is updated, learner progress MUST be preserved as
  follows:
  - **Removed questions**: excluded from future sessions; past answers stay in history but
    stop counting toward indicators.
  - **Changed questions (a new version)**: past answers stay in history but are not
    reused for the new version's spaced revisiting; the new version starts fresh.
  - **Unchanged questions**: progress carries over.

### Key Entities

- **Course Pack**: one certification course. Holds the provider, exam code, language,
  starting and target levels, the syllabus, the exam facts with their check date, the
  official links, and optional per-course rule values.
- **Domain / Sub-skill**: the provider's published syllabus. A domain has a weight range.
  A sub-skill belongs to one domain.
- **Study Item**: a lesson, explanation, or worked incident. Has a sub-skill, source links
  with attribution, optional video links, and an optional licensed transcript.
- **Question (versioned)**: has a stable ID, a version, a domain and sub-skill, scorable
  components, answers, an explanation, and sources.
- **AI Review Record**: one reviewer's blind answer, its challenge result, and its source
  citation, for one question version.
- **Flag**: a challenge to one question version, with an outcome (corrected, removed, or
  closed) and an explanation.
- **Mock Composition**: per-domain counts for a requested size, with warnings.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A contributor can create a valid one-domain pack, with one study item and one
  question, using only the authoring guide, in under 60 minutes.
- **SC-002**: The pack checks catch 100% of the seeded defects in a test pack: missing
  source, unlicensed transcript, duplicate ID, out-of-syllabus tag, and non-official
  practice link.
- **SC-003**: In the pilot, the deliberately ambiguous trap question is sent back for
  revision by the two-reviewer check.
- **SC-004**: In the pilot, the real question passes both AI reviewers and a repository
  owner's review, with every source cited.
- **SC-005**: For AI-200 mocks of 40 or more questions with enough content, every domain's
  share falls inside its published range.
- **SC-006**: For every requested mock size, the per-domain counts add up to the requested
  size, and every out-of-range or short domain is named.
- **SC-007**: A flag can be resolved each of the three ways, and every outcome is
  traceable from the question's history.
- **SC-008**: Updating a pack never loses learner history for unchanged questions.

These criteria measure capability only. No learning-effectiveness targets are set.

## Assumptions

- Contributors are developers with a GitHub Copilot licence, or another AI assistant, and
  run the two AI reviewers themselves. The project pays for no AI service.
  - The pull request stores the review records as evidence.
  - Automated checks verify that the records exist and are complete. They do not re-run
    the AI.
- "Independent reviewers" means two separate AI sessions that share no context. Using
  different models is recommended but not required.
- Packs are authored in this repository, under a dedicated folder per course, and are
  shipped with the app.
- AI-200 facts were checked on 2026-12-15 against Microsoft's study guide. The guide was
  last updated 2026-11-30. Domains and weights match the brief, and the pass mark is 700.
- The audience-profile language for AI-200 is Python. The pack still uses C#, by the
  owner's decision, with Python-reading notes.
- The Microsoft Learn terms are checked for each source page by the contributor, and the
  check is recorded in the attribution.
- GH-600 and other packs are out of scope for this feature. The format must support them
  without changes to the app.
