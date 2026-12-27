# StreamTrust GitHub Action

Run StreamTrust checks against your streaming application's trusted adapter, see results in the job summary, and retain diagnostic reports. This composite action wraps the published CLI without changing its checks or report format.

Action v1.2.7 defaults to StreamTrust CLI 0.21.1. To keep using an older CLI, set the version input explicitly.

To compare two application versions, run the Action once per build with distinct output directories and artifact names. Collect both reports, then run the [CLI comparison](https://github.com/santoshsibyala/streamtrust/tree/v0.21.1#compare-two-application-versions) in a separate step even if verification failed. Keep the original verification statuses. Stop on exit 2. The CLI writes comparison JUnit XML and accepts an optional `--policy` file for reviewed baseline failures. Use `streamtrust history` separately for repeated runs of the same revision.

**Compatibility:** The Action supports Ubuntu and macOS. On Windows it exits before Node setup.

**Versioning:** `v1` receives compatible Action updates; breaking changes go to `v2`. Pin `@v1.2.7` for the exact Action release; the CLI version is selected separately with `version`.

## Quick start

After checking out your repository, installing your app/adapter dependencies and starting any required test services, add:

```yaml
- uses: santoshsibyala/streamtrust-action@v1
  with:
    adapter: ./streamtrust/adapter.mjs
    node-version: '22'
    artifact-name: streamtrust-report
```

The default CLI pin is **0.21.1**. You need an adapter that maps your application's UI/API and authoritative saved state. `npx --yes streamtrust@0.21.1 init` generates a runnable HTTP/SSE teaching example; it initially tests a bundled demo. See the [StreamTrust adapter guide](https://github.com/santoshsibyala/streamtrust#connect-your-application). Available presets are `http`, `librechat`, `vercel-ai`, `nextchat`, `open-webui`, `ragflow`, and [`cherry-studio`](https://github.com/santoshsibyala/streamtrust/tree/v0.21.1/examples/cherry-studio). Cherry Studio requires macOS Apple silicon, the separate v2.2.12 app bundle and an interactive desktop. Generate a fresh adapter for the seventh check, which verifies the first visible text survives orderly quit before the first observed save. Install its generated dependencies with npm install in the adapter folder. The browser presets require the dependencies and setup in their package guides; set `install-dependencies: true` to install the generated adapter dependencies and Chromium. Prepare the application as described in its preset guide.

## Full workflow

Adapted from StreamTrust's existing CI example. Replace `start:test`, port 3000, `/health` and any adapter-specific environment variables with your app's actual test setup. Add builds, disposable database setup, migrations and browser installation before the start step where required.

```yaml
name: Streaming application verification
on: [push, pull_request]
permissions:
  contents: read
jobs:
  verify:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: '22'
          package-manager-cache: false
      - run: npm ci
      - name: Start test app and wait for readiness
        shell: bash
        run: |
          npm run start:test > app.log 2>&1 &
          app_pid=$!
          for attempt in {1..30}; do
            if ! kill -0 "$app_pid" 2>/dev/null; then
              echo 'Test app exited before readiness.'
              exit 1
            fi
            if curl --fail --silent --max-time 2 http://localhost:3000/health; then
              exit 0
            fi
            sleep 2
          done
          echo 'Test app did not become ready in time.'
          exit 1
      - name: Verify streaming behavior
        id: streamtrust
        uses: santoshsibyala/streamtrust-action@v1
        with:
          adapter: ./streamtrust/adapter.mjs
          version: '0.21.1'
          output: reports/streamtrust
          repetitions: '3'
          timeout-ms: '300000'
          artifact-name: streamtrust-report
          fail-on: failures
        env:
          STREAMTRUST_BASE_URL: http://localhost:3000
```

For a monorepo, set `working-directory: apps/chat`; both `adapter` and `output` resolve relative to it. Set up that app's dependencies and services first. For concurrent/matrix invocations use distinct output directories and artifact names. On persistent runners clean old reports explicitly before the job, or use a unique output directory: the Action refuses a nonempty directory to prevent stale evidence from looking like a new result.

## RAGFlow citation checks

Use Ubuntu with Docker Compose, Node 22 and a clean RAGFlow v1.1.0 checkout at `upstream` as described in the [preset guide](https://github.com/santoshsibyala/streamtrust/tree/v0.21.1/examples/ragflow). Generate a fresh adapter to test both single citations and repeated, out-of-order citations after regeneration and reload. Keep any customizations in your old adapter until you have ported them.

```yaml
- run: npx --yes streamtrust@0.21.1 init ragflow
- uses: santoshsibyala/streamtrust-action@v1.2.7
  env:
    STREAMTRUST_RAGFLOW_ROOT: ${{ github.workspace }}/upstream
  with:
    adapter: ragflow/adapter.mjs
    install-dependencies: 'true'
    timeout-ms: '900000'
    repetitions: '3'
    artifact-name: ragflow-browser
```

## LibreChat upgrades

Generate a fresh adapter with `npx --yes streamtrust@0.21.1 init integration --preset librechat`. A newer CLI alone does not upgrade a generated adapter. Use Node 24 and a clean, built checkout. Follow the [preset setup](https://github.com/santoshsibyala/streamtrust/tree/v0.21.1/examples/librechat) for dependencies and revision selection. Chat is the default. Set `STREAMTRUST_LIBRECHAT_SUITES=all` for the 31 checks on v0.8.9.

## Intentional changes in patched builds

Start with a normal run. Review [the rule file example](https://github.com/santoshsibyala/streamtrust/blob/v0.21.1/examples/librechat/README.md#intentional-differences-in-patched-builds) before enabling this option. After preparing the checkout and adapter, supply the file explicitly.

```yaml
- uses: santoshsibyala/streamtrust-action@v1.2.7
  with:
    adapter: ./integration/adapter.mjs
    expected-differences: ./differences.json
    node-version: '24'
    timeout-ms: '900000'
  env:
    STREAMTRUST_LIBRECHAT_ROOT: ${{ github.workspace }}/LibreChat
    STREAMTRUST_LIBRECHAT_COMMIT: current
    STREAMTRUST_LIBRECHAT_SUITES: memory
```

Only exact declared failures receive EXPECTED_DIFFERENCE. Under the default gate an outdated rule (UNEXPECTED_PASS) or an unlisted failure still blocks CI. Missing assertions or invalid files produce exit 2. Summaries include assertion names and reasons. Keep rules free of private information and review changes alongside the patch. A different cause of the same assertion failure can also match.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| `adapter` | Required | Trusted adapter path, relative to working-directory; spaces and shell metacharacters remain literal filename characters. |
| `install-dependencies` | `false` | Run npm install in the trusted adapter folder if a package.json exists, then install Chromium with system dependencies when Playwright is declared. Installation can execute npm lifecycle scripts. |
| `expected-differences` | empty | Optional JSON policy path inside `working-directory`. Requires CLI 0.13.0+. |
| `version` | `0.21.1` | Exact npm SemVer, including prereleases. Ranges, URLs and arbitrary tags are rejected. Explicit `latest` is allowed as an opt-in to a nonreproducible version; prefer an exact pin. |
| `working-directory` | `.` | Existing directory, relative to the workflow workspace. |
| `output` | `reports/streamtrust` | New or empty directory inside working-directory; no symlink components, line breaks or artifact glob characters. |
| `repetitions` | `3` | Integer 1-1000. |
| `timeout-ms` | `300000` | CLI deadline, integer 100-86400000, including adapter setup and cleanup; npm installation time is additional. Use a job timeout too. |
| `node-version` | Empty | If set, use pinned setup-node. Otherwise use Node on PATH; Node below 22 is rejected. |
| `upload-report` | `true` | Literal `true` or `false`. Upload after verifier failure too. |
| `artifact-name` | `streamtrust-report` | 1-128 letters, digits, dots, underscores or hyphens; first character letter/digit. Unique per invocation in a run. |
| `fail-on` | `failures` | `failures`: fail on 1/2; `errors`: fail only on 2; `never`: report only. |

## Outputs and exit codes

| Output | Meaning |
|---|---|
| `exit-code` | Effective verifier result: `0`, `1`, or `2`, independent of fail-on. |
| `report-path` | Absolute path to validated report.json; empty if missing/invalid or validation prevented execution. |
| `expected-difference-count` | Scenario executions with only declared differences. Excluded from pass-count. |
| `pass-count` | Number of PASS scenario executions. |
| `fail-count` | Number of FAIL scenario executions. |
| `unsupported-count` | Number of UNSUPPORTED scenario executions. |
| `harness-error-count` | Number of HARNESS_ERROR scenario executions; suite-level setup/cleanup errors are separate. |

Counts come from report.json, defaulting absent categories to zero for a valid report. They are **scenario repetitions, not individual assertions**. If no valid report exists, counts are empty, not zero.

| Exit | Meaning |
|---|---|
| 0 | All runs passed or had only declared differences. |
| 1 | Unexpected failures, stale rules or unsupported scenarios. |
| 2 | Setup, timeout, harness/cleanup error, invalid input, npm execution failure, or missing/invalid/inconsistent report. |

`fail-on` changes the final verification gate only. It does not suppress failures from GitHub infrastructure, setup-node, artifact uploads, cancellation or missing tooling. An invalid `fail-on` fails closed. A cancelled job may stop before outputs or uploads are produced. Use step-level `continue-on-error: true` only if you also intend to tolerate those operational failures.

## Reports and summary

The CLI writes `report.json`, `junit.xml`, `report.md` and `index.html`. The artifact contains the report directory's non-hidden files and is retained for seven days. Adapter-created evidence files may also be included. Upload is skipped if input validation fails; if npm fails before producing reports, there may be nothing to upload. Malformed report files remain available for diagnosis when generated in this invocation.

The job summary shows the CLI version, exit-code meaning, counts and a scenario/repetition/status table (up to 500 rows). Scenario text is escaped. The first 100 policy decisions show the original verdict, assertion and reason. Raw evidence, metadata and raw suite errors are omitted. The full report supplies those details.

![Successful Ubuntu and macOS tests with a StreamTrust job summary](docs/github-tests.png)

[View the real hosted run and complete summaries](https://github.com/santoshsibyala/streamtrust-action/actions/runs/42166185853).

If npm cannot install the requested CLI version, the Action logs the version and writes an installation diagnostic with exit code 2 to the job summary. Raw npm stderr is withheld.

## Security and compatibility

Adapters execute **trusted local code from your repository**, with the job's filesystem, environment and network permissions. Review adapters and dependencies; use disposable test data and minimal job permissions. Do not execute untrusted fork code in a privileged workflow. No secret is needed by the Action. Custom adapters may need credentials; never put secrets or customer conversations into uploaded evidence. The Action does not redact artifact files or CLI logs.

Inputs reach the wrapper through environment variables. The wrapper invokes `npx` with an argument array and `shell: false`, disables npm install scripts, and never prints the environment. The summary has no dependencies or telemetry. The wrapper performs no independent network requests: npm retrieves the requested package, optional setup-node can retrieve Node, and upload-artifact sends reports to GitHub. Adapters can make their own application requests. Set `upload-report: 'false'` and preinstall Node to avoid the optional setup/upload operations.

All third-party action references are pinned to full commit SHAs. The intended hosted targets are `ubuntu-latest` and `macos-latest`. Local and hosted validation status is recorded in [TEST-RESULTS.md](TEST-RESULTS.md). Windows is not supported; GitHub Enterprise Server is not validated; the artifact action targets GitHub.com. Self-hosted runners must support the pinned actions' Node 24 runtime as well as Node 22+ for StreamTrust.

## Development

No package install is needed for unit tests:

```sh
node --test test/*.test.mjs
node test/integration.mjs
```

The integration script downloads/runs published `streamtrust@0.21.1` in an isolated temporary consumer. GitHub workflows additionally exercise composite step wiring and artifact delivery. See [RELEASING.md](RELEASING.md) for exact hosted test and publishing steps.
