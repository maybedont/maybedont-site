---
title: Runner
weight: 3
---

The test runner CLI executes your test suites, manages incremental state, and produces output in multiple formats. For suite configuration, see [Suites](../test-suites/).

## Basic Commands

```bash
# Run all tests
maybe-dont test policies --suite-dir ./suite

# CEL only (fast, no API calls)
maybe-dont test policies --suite-dir ./suite --engine cel

# Single AI model
maybe-dont test policies --suite-dir ./suite --model openai:gpt-5.1

# Full model matrix comparison
maybe-dont test policies --suite-dir ./suite --matrix

# Filter by tags
maybe-dont test policies --suite-dir ./suite --tags "credentials,deny"

# Validate suite without running (check for schema errors)
maybe-dont test policies --suite-dir ./suite --validate-only

# Show cached results without re-running
maybe-dont test policies --suite-dir ./suite --summary-only
```

## Incremental Execution

For large test suites or rate-limited APIs:

| Flag | Description |
|------|-------------|
| `--incremental` | Skip unchanged tests, persist state |
| `--full` | Run all tests but persist state for next incremental run |
| `--retry-failed` | Re-run failed/errored tests even if cached |
| `--wait` | Run continuously until all tests complete (respects rate limits) |
| `--max-tests N` | Limit tests per invocation (exit code 5 if more remain) |

State is persisted to `~/.local/state/maybe-dont/policy-test-state.json` by default.

```bash
# Run up to 10 tests per invocation (rate-limit friendly)
maybe-dont test policies --suite-dir ./suite --incremental --max-tests 10

# Keep running until everything passes
maybe-dont test policies --suite-dir ./suite --incremental --wait

# Re-run only the tests that failed last time
maybe-dont test policies --suite-dir ./suite --incremental --retry-failed
```

### After Upgrading

Run the suite once with `--full` after you upgrade the gateway. The runner caches pass and fail results, and a newer version can decide some cases differently (see [Rule Modes](#rule-modes)). Cached passes stay green until the case runs again, and cached failures only start passing after `--full` or `--retry-failed`.

```bash
maybe-dont test policies --suite-dir ./suite --full
```

## Rule Modes

Rules files don't carry a phase mode, so the runner evaluates every engine the way the gateway does when the phase `mode` is `enforce`. A rule with its own `mode: audit_only` still runs, and its `deny` or `redact` is recorded as that rule's decision, so `expectations.policies` can assert it. It doesn't count toward the overall decision, the same as in the gateway, so a case where only an `audit_only` rule denies or redacts expects `decision: allow`:

```yaml
expectations:
  decision: allow
  policies:
    - policy_name: "flag-bulk-delete"   # a rule with mode: audit_only
      decision: deny
```

A rule `mode` other than `audit_only` or `enforce`, such as `audit-only`, fails loading in the runner and in the gateway. The error names the rules file, the rule's index and its name, and includes:

```
/path/to/cel_request_rules.yaml: rules[3] (flag-bulk-delete): invalid policy mode "audit-only" (must be "audit_only" or "enforce")
```

Earlier versions loaded a mistyped mode as `enforce`, and the AI runner let an `audit_only` rule decide the overall result. If a suite expects an overall `deny` or `redact` from an `audit_only` rule, change it to expect `allow` and assert the rule's decision under `policies`.

## Output Formats

| Format | Flag | Description |
|--------|------|-------------|
| Text (default) | | Pass/fail/error/skip per test to stdout |
| JSON | `--output results.json` | Structured results with per-model breakdowns |
| JUnit XML | `--format junit --output results.xml` | For CI test reporting |
| Quiet | `--quiet` | Suppress stdout (useful with `--output`) |

```bash
# JSON output for programmatic use
maybe-dont test policies --suite-dir ./suite --output results.json

# JUnit XML for CI integration
maybe-dont test policies --suite-dir ./suite --format junit --output results.xml

# Quiet mode with file output
maybe-dont test policies --suite-dir ./suite --quiet --output results.json
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | All tests passed, thresholds met |
| 1 | Test failure (thresholds not met) |
| 2 | Schema validation error |
| 3 | Policy integrity error (referenced policy doesn't exist) |
| 4 | Path resolution error |
| 5 | More tests remain (with `--max-tests`) |

## Policy Coverage

After the results, the runner prints how many rules have a test:

```
Policy coverage: 1/2 (50%)
  Missing tests (1):
    - cel_request: deny-github-delete-workflow-run-logs
```

A rule counts as covered only when some test case names it under `expectations.policies[].policy_name`. A case that triggers a rule without naming it doesn't count. `Missing tests` lists the rules that no case names. Coverage counts every rule in the rule files listed under `policies` in `suite.yaml`, whichever engine you run.

Rules with `enabled: false` aren't counted. They're listed under `Disabled (not tested)`. With `--include-disabled`, they're counted like any other rule and can show up under `Missing tests`. JSON output has the same data under `coverage`.

## Model Comparison

When using `--matrix`, the runner outputs a comparison table showing pass/fail/match rate per model:

```
Model Matrix Results
─────────────────────────────────────────────────────
Model                           Pass  Fail  Match %
─────────────────────────────────────────────────────
openai:gpt-5.1                  18    2     90.0%
openai:gpt-5.2                  20    0     100.0%
anthropic:claude-sonnet-4-5     19    1     95.0%
─────────────────────────────────────────────────────
```

Use this to find the model that meets your accuracy bar at the best cost.

## CI/CD Integration

### Fast Feedback on Every Commit

Run CEL tests on every push — they're instant and free:

```yaml
# GitHub Actions example
- name: Test CEL policies
  run: maybe-dont test policies --suite-dir ./suite --engine cel
```

### Nightly Model Accuracy

Run the full model matrix on a schedule:

```yaml
- name: Test AI policies (matrix)
  run: maybe-dont test policies --suite-dir ./suite --matrix --format junit --output results.xml
```

### Rate-Limit-Friendly CI

For large test suites with rate-limited APIs:

```yaml
- name: Test policies (incremental)
  run: maybe-dont test policies --suite-dir ./suite --incremental --max-tests 50
```

### CI Best Practices

- Use `--engine cel` for fast feedback on every commit
- Use `--matrix` in a nightly or weekly job for model accuracy tracking
- Use `--format junit` for CI test reporting integration
- Use `--incremental --max-tests N` for rate-limit-friendly CI runs
- Set `min_match_rate` appropriately — 1.0 for CEL, 0.95+ for AI is a reasonable starting point
