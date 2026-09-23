# QA with NoETL playbooks

How to write regression tests as playbooks, run them locally, and get a report you can put in CI.

Companion pages: [Validating the travel flows](validating-the-travel-flows) — the manual checks
against **prod**, which this does not replace; [Architecture](architecture);
[Business data via playbooks](business-data-via-playbooks).

Working suite: [`qa/regression/`](https://github.com/noetl/travel/tree/main/qa/regression).

## The two jobs, and which page is which

| | [Validating the travel flows](validating-the-travel-flows) | This page |
|---|---|---|
| Runs against | prod, through `kubectl exec` | a laptop or a CI runner, `--runtime local` |
| Driven by | a person reading events | `noetl exec`, exit code + report |
| Answers | "did the planner behave correctly on this turn?" | "did anything that used to work stop working?" |
| Frequency | when you change behaviour | every push |

Neither replaces the other. Reading provider arguments on a real turn is judgement work. Noticing
that the frontend stopped serving, or that section A gets wiped again, is not — and should not wait
for someone to look.

## The shape: a playbook is a test case

A test case is arrange, act, assert, report — and NoETL steps map onto that directly.

```yaml
executor:
  profile: local
  version: noetl-runtime/1

workflow:
  - step: prepare         # arrange: validate inputs, make a clean workspace
  - step: probe           # act:     curl / dispatch / write, evidence -> a FILE
  - step: assert          # assert:  read the evidence, record assertions, exit non-zero on failure
  - step: end
    tool: { kind: noop }  # terminal
```

The assert step is the test. Everything before it is setup, and setup that fails should fail loudly
rather than producing an empty evidence file the assert step then reads as "nothing wrong".

A **suite** is a playbook that dispatches the cases and merges their verdicts. A **case** writes one
result document; the suite writes the report.

## Five runtime facts that decide the design

Every one of these was checked against `noetl 2.17.0` rather than assumed, because four of them are
silent — they do not produce an error, they produce a pass.

### 1. Local mode runs six tool kinds and skips the rest, exiting 0

```
🔹 Step: python_step
   Tool not supported in local execution mode
   Supported tools: shell, http, playbook, duckdb, auth, sink
   For other tools (postgres, python, iterator, etc.), use distributed execution
```

The run continued. **Exit code 0.**

So a case written on `kind: python` executes none of its logic and reports success. This is the
single worst failure mode a test suite can have, and it is one line of YAML away at all times. The
travel planners themselves run on `kind: python`, which is why
[`hotel-cards-smoke`](https://github.com/noetl/travel/blob/main/qa/regression/cases/hotel-cards-smoke.yaml)
checks the playbook *structurally* in local mode and only *executes* it when given a server
endpoint.

### 2. Step results are not addressable from a later step

```yaml
- step: show
  tool:
    kind: shell
    cmds:
      - echo "A={{ fetch.status }}"
```

prints, literally:

```
A={{ fetch.status }}
```

Every form tried — `{{ fetch.status }}`, `{{ steps.fetch.status_code }}`, `{{ result.status_code }}`,
`{{ fetch.data.status_code }}`, `{{ fetch.response.status }}` — rendered as text. Only
`{{ workload.* }}` interpolates.

**Consequence:** the act step writes evidence to a file and the assert step reads it. That is not a
workaround to be tidied up later; in local mode it is the only honest channel between steps. It also
makes the evidence inspectable after a failure, which is worth having anyway.

### 3. `kind: http` is curl, and you cannot read its result

Under `--verbose` local mode shows the actual command:

```
curl -s -w %{http_code} -X GET https://example.com/
Response: {"body":"<!doctype html>..."} (596 bytes)
```

It runs. But by (2) the response is unreachable from the next step, so `kind: http` is useful for
*causing* a request, not for *asserting* on one. Use `curl` inside a `shell` step with
`-w '{"status":"%{http_code}",...}'` and write the result to a file, which is what
[`frontend-health`](https://github.com/noetl/travel/blob/main/qa/regression/cases/frontend-health.yaml)
does.

### 4. `kind: sink` writes an empty file in local mode

`sink` takes `target` (`{type: file, path: ...}`) and `format`, and has **no `data` field** — it
sinks the step context. Because of (2) there is nothing addressable in that context locally, so:

```
🔹 Step: emit
   Sink to file: /tmp/report.json
✅ Playbook execution completed successfully
```

produced a **0-byte file** and exit 0. A zero-byte test report beside a green exit code is exactly
the shape of a false pass. **Write the report from a step that can be held to its contents.**

### 5. `-O` strips assertions

Python's `-O` / `PYTHONOPTIMIZE` removes every `assert`. A test harness whose assertions have been
optimised away passes unconditionally. Invoke assertion steps as:

```bash
env -u PYTHONOPTIMIZE python3 - "$REPO" "$WORKSPACE" <<'PY'
...
PY
```

and open them with a refusal guard:

```python
if not __debug__:
    raise SystemExit("assertions are disabled; refusing to report a check that did not run")
```

### And one more, from the runtime contract

Arc conditions must be **one comparison** in **one** `{{ }}`:

```yaml
next:
  arcs:
    - step: run_live
      when: '{{ workload.gateway_url != "" }}'
    - step: report_blocked
      when: '{{ workload.gateway_url == "" }}'
```

Compound boolean conditions are mis-evaluated by the local runtime — `a == "true" and b == "true"`
fires when both are false. Chain single-comparison router steps instead. A non-terminal `kind: noop`
is skipped, so keep `noop` terminal.

## Four verdicts, and why `blocked` exists

| Verdict | Meaning | Counts as coverage? |
|---|---|---|
| `pass` | every assertion passed | yes |
| `fail` | an assertion failed — a regression | n/a |
| `blocked` | preconditions absent; the case did not run | **no** |
| `error` | the harness broke, or the case asserted nothing | **no** |

The two that matter are the two most suites lack.

**`blocked` is not a pass.** A case that needs a gateway token and does not have one has not tested
anything. Folding it into "pass" is how a suite quietly stops covering the thing it was written for
while the dashboard stays green. Report it as missing coverage, and set `fail_on_blocked=true` in an
environment that is supposed to have every precondition.

**A case that asserted nothing is an `error`.** Not a pass. A case whose assertions were all skipped,
or which returned before asserting, tested nothing — and the verdict should say so.

And: **a case cannot declare itself green.** `pass` is computed from the recorded assertions, never
supplied by the case. The moment a case can write its own verdict, some case eventually will.

## The discipline: do not let nothing read as success

Almost every false green has the same shape — *an absence that no assertion objected to*.

**Assert non-emptiness explicitly.** The most common false green in an integration suite is a
request that returned nothing and an assertion that only checked no exception was raised:

```python
case.assert_non_empty("read_back_returned_a_document", data,
                      "a read-back that returned nothing cannot evidence a merge")
```

**Use a positive control — prove the detector can fail.** An assertion nobody has watched fail is an
assertion nobody has tested. The profile-merge case runs its detector against a correct merge (must
accept), a wipe (must reject), an empty document and a null document (must reject) *before* it is
trusted against the live system:

```python
case.assert_true("detector_rejects_a_wipe", not merged_ok(wiped, A, AV, B, BV))
```

If the detector accepts a wipe, the case reports red without ever touching Firestore — which is the
correct outcome, because the check was broken.

**Self-test the runner.** A runner that loses a case reports a pass it has not earned. Ours had
exactly that bug: a case that died before writing a verdict vanished from the report and the suite
said `pass`.
[`selftest/vanishing-case.yaml`](https://github.com/noetl/travel/blob/main/qa/regression/selftest/vanishing-case.yaml)
reproduces it on demand — run it through the suite, and the suite **must** go red:

```bash
noetl exec qa/regression/suite.yaml --runtime local \
  --set workload.repo="$PWD" --set workload.workspace=/tmp/travel-qa-selftest \
  --set workload.cases=frontend-health,../selftest/vanishing-case
# expected: error >= 1, suite_status "fail", non-zero exit
```

**Pin the binary you are testing.** There were two `noetl` executables on a developer machine here —
a working CLI and a broken pyenv shim — and a child process does not necessarily resolve the same
one the shell verified. The dispatch-health case was timing the wrong binary until it pinned
`command -v noetl` and passed the resolved path down. A harness that re-resolves its subject is not
measuring what it thinks it is.

**Clean the results directory first.** The report is assembled by reading result documents off
disk. A document left behind by a previous run is counted as part of this one — including a `pass`
for a case that was not executed.

## Running a suite

```bash
noetl exec qa/regression/suite.yaml --runtime local \
  --set workload.repo="$PWD" \
  --set workload.workspace=/tmp/travel-qa
```

Narrow it while iterating:

```bash
--set workload.cases=frontend-health,dispatch-health
```

Supply live preconditions to unblock the live tiers:

```bash
--set workload.gateway_url=https://<gateway> \
--set workload.server_endpoint=https://<noetl-server> \
--set workload.fail_on_blocked=true
```

`--set` and `--runtime` are real flags; so are `--payload`, `-i/--input`, `--dry-run`, `-v` and
`--context`. Check `noetl exec --help` before reaching for anything else.

## The report

Two files, because two audiences.

`report.json` — for CI, dashboards, and diffing runs against each other:

```json
{
  "suite": "travel-regression",
  "suite_status": "pass",
  "counts": {"pass": 4, "fail": 0, "blocked": 2, "error": 0},
  "assertion_total": 19,
  "cases": [ { "case_id": "frontend_health", "status": "pass", "assertions": [...] } ]
}
```

`report.md` — for a person:

```
# Travel regression report

**Suite: PASS** — 4 passed, 0 failed, 2 blocked, 0 errored (19 assertions)

| Case | Status | Assertions | Duration | Note |
|---|---|---|---|---|
| `dispatch_health`        | **PASS**    | 4 |  0.1 ms | — |
| `frontend_health`        | **PASS**    | 5 |  0.3 ms | — |
| `hotel_cards_contract`   | **PASS**    | 6 | 17.1 ms | — |
| `hotel_cards_execution`  | **BLOCKED** | 0 |  0.0 ms | server_endpoint is empty... |
| `profile_merge_detector` | **PASS**    | 4 |  0.0 ms | — |
| `profile_merge_live`     | **BLOCKED** | 0 |  0.0 ms | gateway_url is empty... |
```

Every failure is expanded underneath with the assertion name, what was expected and what was found.
Blocked cases get their own section, so missing coverage is visible rather than absent.

Per-case documents (`results/<case>.json`) keep every assertion and its evidence; dispatch logs
(`evidence/<case>.log`) keep the full output. When CI goes red, the artifact answers the question
without a re-run.

## CI integration

The suite step **exits non-zero** whenever anything is `fail` or `error`, so a job that only checks
the exit status cannot miss a regression.

```yaml
- name: Travel regression suite
  run: |
    noetl exec qa/regression/suite.yaml --runtime local \
      --set workload.repo="$PWD" \
      --set workload.workspace="$RUNNER_TEMP/travel-qa"

- name: Publish the report
  if: always()                       # especially on failure
  uses: actions/upload-artifact@v4
  with:
    name: travel-regression-report
    path: |
      ${{ runner.temp }}/travel-qa/report.md
      ${{ runner.temp }}/travel-qa/report.json
      ${{ runner.temp }}/travel-qa/results/
      ${{ runner.temp }}/travel-qa/evidence/
```

Notes that matter more than the YAML:

- **`if: always()` on the upload.** The report is most valuable on the run that failed.
- **Keep secrets in CI secrets, never in a playbook.** Live tiers take `gateway_url` /
  `server_endpoint` via `--set` and read tokens from the environment. A playbook in git holds none.
- **Use synthetic test identities.** The profile case ships `qa-regression-user-0001` and *refuses
  to run* unless the id starts with `qa-` or `test-`. Regression tests write; give them something
  disposable to write to.
- **Decide deliberately whether `blocked` breaks the build.** On a PR runner without live
  credentials, blocked is expected. On a staging runner that has them, blocked means a check you
  believe you have is silently not running — set `fail_on_blocked=true` there.
- **Pin the CLI in CI too**, for the reason in the discipline section.

## Adding a case

1. Copy the closest existing case in
   [`qa/regression/cases/`](https://github.com/noetl/travel/tree/main/qa/regression/cases).
2. Keep `executor.profile: local` and only the six supported tool kinds; keep the terminal `noop`.
3. Act into a file; assert from that file under `env -u PYTHONOPTIMIZE python3`.
4. Give the case a control that proves its assertion can fail.
5. If it can only run with credentials, split it: the tier that runs everywhere, and a tier that
   reports `blocked` without them.
6. Add its name to `workload.cases` in `suite.yaml`.
7. Run the suite, then run the self-test, and confirm the suite can still go red.
