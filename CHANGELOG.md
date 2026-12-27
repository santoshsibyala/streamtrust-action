# Changelog

## v1.2.7

- Default to StreamTrust CLI 0.21.1. Explicit CLI version pins still take precedence.
- Generate a fresh [Cherry Studio adapter](https://github.com/santoshsibyala/streamtrust/tree/v0.21.1/examples/cherry-studio) for the early-quit check. It verifies the first visible text on disk before restart and on disk and screen after reopening.

## v1.2.6

- Default to StreamTrust CLI 0.21.0. Explicit CLI version pins still take precedence.
- Generate a fresh [Cherry Studio adapter](https://github.com/santoshsibyala/streamtrust/tree/v0.21.0/examples/cherry-studio) to check orderly quit while text is arriving and with two active topics.
- The [LibreChat preset](https://github.com/santoshsibyala/streamtrust/tree/v0.21.0/examples/librechat) supports the pinned v0.9.0-rc1 checkout. The default checkout is unchanged.

## v1.2.5

- Default to StreamTrust CLI 0.20.1. Explicit CLI version pins still take precedence.
- The [Cherry Studio preset](https://github.com/santoshsibyala/streamtrust/tree/v0.20.1/examples/cherry-studio) checks the interrupted turn and restart warning after forced termination. Partial text retention is recorded separately. Generate a fresh adapter to pick up the change.

## v1.2.4

- Default to StreamTrust CLI 0.20.0. Explicit version pins continue to take precedence.
- The [Cherry Studio preset](https://github.com/santoshsibyala/streamtrust/tree/v0.20.0/examples/cherry-studio) checks desktop recovery and assistant switching on macOS Apple silicon with a separately installed v2.2.12 app. Existing adapters remain unchanged.
- Bound retries for transient artifact downloads in the Action test workflow.

## v1.2.3

- Default to StreamTrust CLI 0.19.0. Existing explicit version pins still take precedence.
- The Action verifies one build per invocation. Run [comparison and history commands](https://github.com/santoshsibyala/streamtrust/tree/v0.19.0#compare-two-application-versions) separately on saved reports. Regression policies are opt-in.

## v1.2.2

- Default to StreamTrust CLI 0.16.0. Explicit CLI pins still take precedence.
- The Action continues to verify one build per invocation. To compare two builds, retain both reports and run the [CLI comparison](https://github.com/santoshsibyala/streamtrust/tree/v0.16.0#compare-two-application-versions) in a separate step.

## v1.2.1

- Default to StreamTrust 0.14.0. Explicit CLI pins still take precedence.
- Add a RAGFlow v1.1.0 workflow that checks single and repeated, out-of-order citations after regeneration and reload.
- To pick up the multi-citation scenario contributed by @IMaLLinn, run `npx --yes streamtrust@0.14.0 init ragflow` in a fresh directory and port any local adapter changes. Updating the Action alone leaves existing generated files unchanged.

## v1.2.0

- Default to StreamTrust 0.13.0. Explicit older CLI pins remain supported without a policy.
- Accept an optional `expected-differences` JSON file inside the working directory. Report matching cases separately through `expected-difference-count` and the job summary.
- Show the raw verdict, assertion and reason. The default gate still blocks unexpected failures, obsolete rules and harness errors.

## v1.1.2

- Default to StreamTrust 0.10.0 in the Action and runtime fallback. Explicit CLI pins still take precedence.
- Refresh generated LibreChat adapters separately to opt into agents, MCP, prompts, memory and Scheduled Chats. The default suite remains chat.

## v1.1.1

- Default to published StreamTrust 0.6.2, including the LibreChat selected-model selector/timing fix. Keep the metadata default and runtime fallback aligned.
- Update published-package tests and examples to 0.6.2. Existing generated adapters must be regenerated or updated separately.

## v1.1.0

- Add opt-in installation of a generated browser adapter's dependencies and Chromium.
- Default to StreamTrust 0.6.1. The CLI's 0.6.0 release renamed HTTP/SSE, NextChat and Open WebUI scenarios. Update filters using the [migration table](https://github.com/santoshsibyala/streamtrust/blob/v0.6.0/CHANGELOG.md#breaking-changes).


## v1.0.1

- Default to StreamTrust CLI 0.5.0.
- Reject Windows runners before Node setup and report npm installation failures with the requested version and exit code 2.
- Set the Action author to Santosh Sibyala.

## v1.0.0 - 2026-11-05

- Composite wrapper around pinned StreamTrust 0.3.0.
- Optional Node setup, validated inputs, argument-array CLI invocation.
- Job summary, scenario counts, report upload and configurable failure policy.
- Reject stale, malformed and mismatched reports.
- Ubuntu/macOS test workflows, deliberate failure workflow and local tests.
- No changes to StreamTrust verification logic or report format.
