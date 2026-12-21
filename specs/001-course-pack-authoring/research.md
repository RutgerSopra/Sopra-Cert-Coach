<!-- AI_DISCLAIMER v1.0 -->
# Research: Course-Pack Format and Authoring Pipeline

> This file has been created (totally or partially) with the assistance of artificial intelligence tools.
> All content has been generated under the direct supervision of a named individual,
> and under the AI.Backbone Orchestrator Compliance framework

**Date**: 2026-12-17 | **Plan**: [plan.md](./plan.md)

Sources were read on 2026-12-17. Items marked *Not verified* were not confirmed from a source.

## 1. .NET version

- **Decision**: .NET 10 (LTS).
- **Rationale**: The constitution requires .NET. Per [Microsoft's support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core), .NET 10 is LTS and supported until 2028-11-14. .NET 8 and .NET 9 are out of support since 2026-11-10.
- **Alternatives**: .NET 11 (STS) has a shorter support period (also until 2028-11-14 per the policy table, but it is not LTS).

## 2. JSON validation

- **Decision**: Use JsonSchema.Net for JSON Schema (draft 2020-12) validation, with code for rules that a schema cannot express.
- **Free-use check**: The project's [MIT licence](https://raw.githubusercontent.com/gregsdennis/json-everything/master/LICENSE) was checked on 2026-12-17. MIT permits free use, modification, and redistribution, provided the copyright and permission notice is included with copies or substantial portions. This meets the user's requirement to use JsonSchema.Net only if it is free to use.
- **Rationale**: The [package](https://www.nuget.org/packages/JsonSchema.Net) documents support for draft 2020-12 and targets .NET 8 or higher. A schema checks required fields and types. Code checks cross-field rules, such as "the required number of choices equals the number of correct options" and "every correct option exists in the options".
- **Alternatives**: Hand-written validation with `System.Text.Json` (no third-party package, but more code and no reusable schema for editors); NJsonSchema (MIT) was considered, but is not selected.
- **Verification task**: Confirm the selected package version and its dependencies are permissively licensed, and test that the validator enforces every keyword used by the contract schemas.

## 3. Blind AI review runner

- **Decision**: The local review tool calls GitHub Copilot CLI in its non-interactive mode (`copilot -p "<prompt>"`), once per question version, from an empty temporary folder, and writes the review record.
- **Rationale**: [GitHub documents](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/set-session-limit) running the CLI programmatically with `-p`. A separate process per question gives a separate session with no authoring conversation.
- **Blindness risk**: Copilot CLI may read and run files in its working folder, and it loads repository instructions automatically ([overview](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/overview)). If the tool ran inside the repository, the AI could read the answer key. The tool therefore MUST run in an empty temporary folder, pass only the key-free question text, and restrict tool use ([allowing and denying tools](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools)).
- **Cost**: Copilot CLI usage consumes GitHub AI Credits (1 credit = $0.01 USD). The owner approved this cost on 2026-12-17 (constitution Principle VII). The tool SHOULD pass a per-run limit (`--max-ai-credits`, minimum 30, public preview) so one review cannot run without bound.
- **Alternatives**: Another AI service through its API (needs an account and key, and costs money).
- **Spike required**: Confirm that a scripted run starts a fresh session, can be restricted from reading files, and returns output the tool can parse.

## 3b. Binding a review record to one question version

- **Decision**: Each review record stores a SHA-256 hash of the question's canonical content (ID, version, options, required selections, correct answers, explanation, sources). The PR check recomputes the hash and rejects a record whose hash differs.
- **Rationale**: FR-010 requires a record for the exact content and version. A hash detects an edit made after the review, even if the version number did not change.
- **Alternatives**: Compare only ID and version (misses edits without a version change).

## 4. PR checks and merge rules (GitHub)

- **Decision**: Run the validator in a required status check. Protect the publishing branch with a branch protection rule or ruleset that requires a pull request, the status check, a code-owner review, and dismissal of stale approvals. Apply the rules to administrators.
- **Rationale**: [GitHub protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) can require status checks and code-owner reviews. Stale-approval dismissal matches FR-012 (an edit invalidates a prior owner approval). By default these rules do not apply to administrators, so the "do not allow bypassing" setting is needed for FR-007.
- **Alternatives**: Host-neutral setup (the validator stays a normal command, so another host can run it later; the owner chose GitHub).
- **Plan check**: The owner confirmed on 2026-12-17 that the GitHub plan supports these rules. The repository has no remote yet, so this is not yet set up.

## 5. Mock composition and rotation

- **Decision**: One implementation in the shared .NET library, used by the validator tests and the learner app backend. The rotation state (per course) is stored in the learner app's SQLite database. The random source is injected so tests are deterministic.
- **Rationale**: One implementation avoids two different results for the same pack. FR-015 requires rotation to survive restarts.
- **Alternatives**: Separate implementations in the app and the tools (risk of drift).

## Open items for the owner

| Item | Status |
|------|--------|
| AI credit cost for review runs | Approved by the owner, 2026-12-17 |
| GitHub plan and branch rules | Confirmed by the owner, 2026-12-17 |
| JSON validation library | JsonSchema.Net is selected because its MIT licence permits free use subject to the notice requirement |

No owner decisions block implementation. The Copilot CLI spike in item 3 and the schema-keyword and dependency-licence checks in item 2 are the first tasks.
