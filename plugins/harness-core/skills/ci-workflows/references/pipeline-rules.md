# Pipeline and runner rules

## Order and signals
- Cheapest check first, stop at the first failure.
- One step per signal (lint, unit, coverage, build), so a red run names its cause in the step title.
- The check on every push aims at under 5 minutes and stays under 10. Over that, move the slow part to its own job or schedule.
- A scheduled full run is a flake detector: its findings become tasks and do not block unrelated pushes.
- Docs-only changes skip heavy jobs. A commit they skip reads as "not applicable" only when the path filter proves it; a missing run is never success.
- No parallel fan-out unless the runners can take it.

## Gates that really gate
- A check step fails the run on a finding. Prove it once with a known-bad input.
- `continue-on-error: true` needs a reason beside it and a reader for its result.

## Build once
- Build the release artifact once, keep it, give the same file to every stage.
- Pin runtime, toolchain and base image.
- A workflow edit does not release by itself.

## Runners
- A runner in an unknown state is rebuilt from its definition, not repaired by hand.
- Setup scripts are idempotent; test the rerun, not only the clean install.
- Cache key is a hash of the lock files. Never cache secrets.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
