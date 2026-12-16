---
workflow: spec-kit
trigger: user
date: '2026-12-14'
status: draft
inputDocuments:
  - .specify/memory/constitution.md
changeHistory:
  - date: '2026-12-14'
    description: Initial constitution draft by the Spec Orchestrator
    changes:
      - Incorporated the owner's initial decisions for AI-200 Teacher.
  - date: '2026-12-16'
    description: Aligned the document with the current project constitution
    changes:
      - Replaced the earlier single-exam rules with the current multi-course governance.
holisticQualityRating: not-rated
overallStatus: not-reviewed
---
<!-- AI_DISCLAIMER v1.0 -->
# SopraCertCoach Constitution

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

This workflow copy reflects [the project constitution](../../.specify/memory/constitution.md)
version 3.0.0. If the documents differ, follow the project constitution.

SopraCertCoach is a local learning app that helps developers prepare for certification
exams. Each course is a content pack containing syllabus domains and weights, exam facts,
study items with sources, videos, and practice questions. Learners can study several
courses in one installation, with separate progress per course. The interface is English.

Hard boundaries use **MUST**. Everything else is guidance (**SHOULD**), which a spec or
plan can adapt if it explains why.

## Core Principles

### I. Local-First Privacy

- The app MUST run entirely on the learner's own machine, as a local web app at localhost.
- It MUST NOT store personal data, create accounts, or send learner data off the machine.
- It MUST NOT include remote telemetry, cloud hosting, or sync.
- The app needs the network only when the learner opens external links.

### II. Honest Learning Claims

- The app MUST NOT promise or imply that the learner will pass an exam.
- Any score that imitates an exam MUST be labelled as an estimate, not an official score.
- Capability tests SHOULD stay separate from claims of learning effectiveness. No
  effectiveness targets are set yet.

### III. Courses as Content Packs

- A course SHOULD be added as a data pack, not as code, so new exams need no app changes.
- Each pack SHOULD declare its assumed learner starting level and target level, taken from
  the provider's published audience profile.
- Every study item MUST have a source link and an attribution.
- Videos MAY be linked.
- A transcript or other third-party text MUST be included only when the pack records the
  licence or permission for it. Otherwise the pack links to the source.
- Practice questions MUST be original, AI-authored multiple-choice questions.
  - Before merge, each new or changed question MUST pass one independent AI review.
    The reviewer solves the question without the answer key, challenges the answer and
    cites the official sources. Failed or missing reviews MUST block merge.
  - A repository owner MUST approve the pull request's review process before merge.
    Individual human review of every question is not required.
  - Questions MUST NOT be copied from real exams, exam dumps, or third-party practice exams.
- Anyone MAY flag a question by opening a pull request or issue that names the course,
  question ID and version, and problem. At least one repository owner MUST resolve each
  flag: approve a fix, remove the question, or close the flag with an explanation.
- A pack MAY link to the provider's own free official practice assessment. The link is
  link-only: no content is copied.
- The app itself MUST NOT generate questions with AI at runtime.
- Exam facts and domain weights SHOULD be checked against the official exam page when a
  pack is created or updated, and the date of that check SHOULD be recorded.

### IV. Accessible and On-Brand

- Every screen MUST meet WCAG 2.2 AA, including keyboard operation, visible unobscured
  focus, screen-reader-accessible answers and scores, accessible timers, and validation
  errors described in text and linked to their fields.
- The interface SHOULD follow the Sopra Steria design. Where the design conflicts with
  WCAG 2.2 AA, accessibility wins.
- Each user-facing feature SHOULD get a manual accessibility check.

### V. Rules Live in Specs

- Exact learning rules SHOULD be defined and versioned in feature specs, not in this
  constitution. Examples include question counts, spaced-revisiting steps,
  knowledge-indicator bands, and mock-exam score estimates.
- Where a rule differs by course, the content pack SHOULD supply the value.
- Every implemented rule SHOULD have automated tests, including boundary values and
  empty or sparse content.
- Assumptions MUST NOT become requirements without the owner's confirmation.

### VI. Durable Local Data

- Progress SHOULD survive restarts and SHOULD never be deleted automatically.
- A reset MUST require explicit confirmation.
- The app SHOULD back up data and recover from damaged storage.
- Learners SHOULD be able to find where their data and logs are stored.
- Missing or sparse content SHOULD show clear empty states, never errors.

### VII. Evolve in Small Steps

- Scope SHOULD grow feature by feature: one spec per capability, not one large spec.
- Choose the simplest design that works. Added complexity SHOULD be justified in the plan.
- Only free resources MAY be used. Any cost MUST have the owner's prior approval.
- Dependencies SHOULD be free, permissively licensed, and few. Secrets MUST NOT be stored
  in source code.

## Platform Constraints

| Area | Constraint |
|------|------------|
| Frontend | React, in a modern browser. Versions are chosen in the plan. |
| Backend | .NET. Versions are chosen in the plan. |
| Runtime | Docker on any operating system that runs Docker. |
| Storage | SQLite in a Docker volume. Removing the volume removes all learner data. |
| Users | One learner per installation, with many courses. No accounts. |
| Out of scope | Desktop app, installer, code signing, mobile or tablet, and cloud hosting. |
| Source control | Any git host. Course packs and code are contributed through pull requests. |

## Workflow

- Each capability goes through Spec Kit: `/speckit-specify`, then `/speckit-clarify`,
  then `/speckit-plan`, then `/speckit-tasks`, then `/speckit-implement`.
  `/speckit-analyze` is recommended before implementation.
- The owner approves each spec and plan before that capability is implemented.
- There is no fixed deadline. Priorities are set per feature.

## Governance

- This constitution guides all work on SopraCertCoach.
- Amendments need the owner's approval and a version bump:
  - MAJOR: a principle is removed or redefined;
  - MINOR: a principle or section is added;
  - PATCH: wording only.
- Plans SHOULD include a short Constitution Check against Principles I-VII.

**Version**: 3.0.0 | **Ratified**: 2026-12-15 | **Last Amended**: 2026-12-16
