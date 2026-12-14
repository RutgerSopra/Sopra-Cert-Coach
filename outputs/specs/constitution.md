---
workflow: spec-kit
trigger: user
date: 2026-12-14T11:02:17+01:00
status: draft
inputDocuments: []
changeHistory:
  - date: 2026-12-14T11:02:17+01:00
    author: spec-orchestrator
    changes: Initial constitution draft, incorporating owner answers (AI-200 Teacher name, stack versions deferred to plan, mock-exam warn-and-run, empty bank blocks, any git host)
holisticQualityRating: pending
overallStatus: pending-owner-approval
---
<!-- AI_DISCLAIMER v1.0 -->
# AI-200 Teacher Constitution

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

## 1. Product identity

- **Name:** AI-200 Teacher.
- **Purpose:** a local learning programme for one developer preparing for the Microsoft AI-200 exam: find weak topics, study source-linked material, practise with explanations, revisit missed questions, and take mock exams.
- **Non-promise:** the product does not guarantee that the learner passes.
- **Deadline:** 31 January 2027.
- **Language:** English UI only.

## 2. Architecture and technology

- **Shape:** local web application. React frontend, .NET backend, both run in Docker on the learner's machine and are opened at localhost in a modern browser.
- **Users:** one learner per installation.
- **Storage:** SQLite, held in a Docker volume that survives container restarts.
- **Versions and test runner:** decided in the plan, after verifying current releases.
- **Cloud:** none for the product. Azure appears only as exam subject matter.
- **Source control:** any git host.

## 3. Platform scope

- Any operating system that runs Docker.
- No desktop app, installer, packaging, code signing, or mobile/tablet support.
- No accounts, no cloud hosting, no sync, no transfer between machines.

## 4. Privacy and data

- Store no personal data.
- Send no learner data off the machine. Add no remote telemetry.
- Internet is used only when the learner opens source links.
- No automatic deletion of progress.
- Progress reset requires explicit learner confirmation. Removing the Docker volume removes all stored learner data.

## 5. Content rules

- Study material uses Microsoft Learn, with attribution. Check the terms of each page before use.
- Every study item has at least one source link and attribution.
- Background concepts have clickable explanations.
- YouTube may be linked. Do not copy transcripts.
- Questions are written by the product owner.
- Do not copy questions from third-party exam simulators.
- Do not generate questions with AI at runtime.
- The existing source list is references only. It is not verified content, licensing approval, or a validated question bank.
- Zero study items or questions for a sub-skill is allowed and must show a clear empty state.

## 6. Exam syllabus

- Cover the full official AI-200 study guide. Recheck the current guide before authoring content.
- DOM-1: containerised solutions on Azure, 20–25%.
- DOM-2: AI solutions using Azure data management services, 25–30%.
- DOM-3: connecting to and consuming Azure services, 20–25%.
- DOM-4: securing, monitoring, and troubleshooting Azure solutions, 20–25%.
- Exam facts recorded from the brief, to be verified against Microsoft's official material: 120 minutes; 700 pass reference on a 1–1000 scale; one point per correct question component; no guessing penalty.

## 7. Practice and feedback rules

- No diagnostic test is required to start.
- Before each session, the learner chooses a question count. Default is 20, capped by available questions.
- Feedback mode per session: per answer or at session end.
- One point per correctly answered component. Incorrect components are not penalised.
- Practice answers persist when submitted.
- Interrupted practice sessions are not resumable.

## 8. Spaced revisiting of missed questions

- A missed question returns in the same session until it has been answered correctly three times, or the session ends.
- It then returns at the next session, then after 1, 3, and 7 days. One correct answer is needed at each step.
- An incorrect answer returns it to the first spaced step.
- It is retired after a correct answer at the 7-day step.
- If an exam date is set, each retired question returns once during the final seven days. An incorrect answer in that review restarts the rule.

## 9. Knowledge indicator

- Before any answers: show "not assessed".
- Otherwise: a whole-number level 1–5 per domain.
- Basis: exponentially recency-weighted correct-component percentage, half-life of 100 component answers.
- Time alone does not change the indicator.
- Bands: 1 below 40%; 2 at 40–59%; 3 at 60–69%; 4 at 70–84%; 5 at 85% or higher.

## 10. Mock exams

- Learner chooses question count (whole number, at least 1) and time (whole number, 1–1,440 minutes).
- Domain counts approximate official domain weights.
- Before starting, warn if any domain receives zero questions or content is short. Name the short or empty domains. The learner may then still start the exam.
- Feedback is withheld until the end. Flagging and review are allowed.
- Result shows an explicitly labelled estimated score, a 700 reference, text values for domain results, and an explanation of the estimate.
- Estimate formula: `round(1 + 999 × S)`, where `S` is the weighted correct share across domains, using normalised official weight-range midpoints. A 70% weighted share gives 700.
- The estimate is not an official Microsoft score.
- Finished mock answers count toward indicators. Missed mock questions enter the first spaced step.
- An interrupted mock stores no answers and no result.
- If there are no questions at all, practice and mock exams cannot start. The app explains why.

## 11. Progress, backup, and recovery

- Keep three newest backups of learner data, taken at each app start.
- At startup, check store integrity.
- If the store is invalid, inform the learner and restore the newest valid backup, if one exists.
- Diagnostics screen, reachable within two interactions, shows app version, data location, and log location.

## 12. Accessibility

- Target WCAG 2.2 AA.
- Full keyboard operation.
- Visible, unobscured focus.
- Answers and score values are readable by screen readers.
- Timers are accessible.
- Validation errors are linked to their fields in text.
- Manual accessibility checks are part of verification.

## 13. Security and dependencies

- No unapproved costs. Use free resources only.
- Owner's prior approval is required before any cost.
- No secrets in source code.
- Keep dependencies permissive-licensed and minimal.

## 14. Testing and quality

- Capability acceptance tests cover the rules in sections 7–11.
- Learning-effectiveness evidence is kept separate from these tests.
- No learning-success targets are approved. Pass rate, retention, and enjoyment are deferred to future brainstorming.

## 15. Documentation

- Keep docs current when a feature ships.
- Attribution for every external source is recorded with the content.

## 16. Governance

- Spec, plan, and tasks each require owner approval before the next stage.
- No implementation starts before the specification and plan are approved.

## 17. Open items

- Minimum content per sub-skill: not approved.
- Learning-success measures: deferred.
- Mock exam behaviour beyond warn-and-run: owner to confirm during spec.
- `.backbone-settings.json` needs correction: `projectName` holds the whole brief, and `needsAccessibility` is false although WCAG 2.2 AA is required.
