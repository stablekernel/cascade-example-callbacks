# cascade-example-callbacks

A cascade fleet example that exercises per-callback security: secrets opt-in,
least-privilege permissions, OIDC id-token propagation, dependency ordering, and
the retry wrapper. Each callback's callee reports what it received so the
scenario suite can assert the posture took effect at the callee, not just that
it was emitted.

## Callbacks under test

The manifest declares build callbacks with distinct security postures, each
backed by a callee reusable workflow that asserts and reports its posture:

| Callback | Posture | Callee |
| --- | --- | --- |
| `build-secret` | opts in to an explicit secret (`CALLBACK_SHARED_SECRET`) | `callee-secret.yaml` asserts the secret arrived non-empty |
| `build-perms` | explicit least-privilege `permissions` | `callee-perms.yaml` reports the capped token scopes |
| `build-oidc` | `id-token: write` for OIDC | `callee-oidc.yaml` mints an OIDC token and asserts it was issued |
| `build-needs` | `depends_on: build-perms` + `retries: 2` | `callee-needs.yaml` reports it ran after its dependency |
| `build-gated` | path-filtered (`gated/**`), no secrets | `callee-gated.yaml` reports it ran |

A `deploy-app` deploy and two environments (`staging`, `prod`) give the repo a
valid promote chain; the postures above ride on the build callbacks. A build
with empty triggers fires on every orchestrate run; `build-gated` is filtered
to `gated/**`, and since v1.3.0 a filtered build runs on every orchestrate
until it has a recorded success, even when its triggers do not match.

`callee-withheld.yaml` is not a manifest callback: it declares a secret that is
intentionally not set, and it always fails, so as a manifest build it would run
on every orchestrate and turn each run red. The scenario suite proves the
withheld-secret negative by dispatching it standalone instead.

## Scenario suite

`scenario-suite.yaml` merges a source change (touching both `src/` and
`gated/`) to drive an orchestrate run, then reads that run's jobs and asserts
each callee's conclusion, the needs ordering, and the retry-wrapper presence.
It then dispatches orchestrate a second time with no source change and asserts
`build-gated` is skipped (its success was recorded by the merge run) while
`build-secret` still runs. Finally it dispatches `callee-withheld.yaml`
standalone and registers that run as an expected failure. Every run the suite
causes is recorded in the fleet ledger, and the final reconcile job fails on any
unregistered run that failed or was cancelled (unregistered successful or
skipped runs are benign).
