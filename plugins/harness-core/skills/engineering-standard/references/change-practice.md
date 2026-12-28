# Changing stored formats and landing large changes

## Stored formats (saves, protocol, database, settings)
- Treat the format as an interface: add fields with defaults so old readers keep working, and ship the data change before the code that needs it. Expand, migrate, contract; never mutate in place.
- Version the format. Ship a forward step, and a backward step if downgrades are supported.
- Test a migration on saved real old states and on full-size data.

## Unfinished work on the trunk
- Hide it behind a run-time switch so the trunk stays releasable. Each switch has an owner and a removal task.
- Too big for small steps: add an abstraction at the seam, move callers to it, build the new version off the live path, switch, delete the old.

## Fixing
- A step done by hand twice is automated before the third time.
- A refactor is its own commit, never mixed with a behaviour change.
- Retry only the one call that is nondeterministic, with a cap and a log line. Every retry, skip or disable gets a row with a removal date.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
