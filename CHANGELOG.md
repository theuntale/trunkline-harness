# Changelog

## Unreleased

- Workflow: the same obstacle met twice is fixed at its cause, not worked around again.

## 1.0.1

- Gate: a dirty working tree fails the check; a defaults table for the push hook (input and output, what counts as a push to `main`, patch-id, stamp, secret files); missing-script and timeout behaviour of hooks; secrets scan step; definitions of `risk` and `verify`.
- Adopting: prompts for the deny list and the CI verdict; `close` in the factory prompt; more gate tests.
- Automatic revert: what happens without a CI result on the parent, and that direct pushes are not covered.
- Security: token permissions by job; limits of the guards the agent can edit; intake as untrusted input.
- Dispatcher stub includes the CI verdict step. Task template no longer enables the CI standard at once.
- Terms table, corrected rework definition, smaller wording fixes.

## 1.0.0

- First tagged release.

<sub>Copyright 2026 TheUntale · SPDX-License-Identifier: Apache-2.0 · https://github.com/theuntale/trunkline-harness</sub>
