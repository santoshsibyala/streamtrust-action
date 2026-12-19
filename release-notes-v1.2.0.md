## v1.2.0

- Default to StreamTrust 0.13.0. Explicit older CLI pins remain supported without a policy.
- Accept an optional `expected-differences` JSON file inside the working directory. Report matching cases separately through `expected-difference-count` and the job summary.
- Show the raw verdict, assertion and reason. The default gate still blocks unexpected failures, obsolete rules and harness errors.
