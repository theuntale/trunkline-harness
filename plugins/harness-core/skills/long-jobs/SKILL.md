---
name: long-jobs
description: "Run heavy or slow compute (renders, media generation, benchmarks, sweeps, long test batches) without a session waiting on it: batch, submit, note how to collect, end, collect in a fresh session. Use when a command will run longer than a few minutes, or when a queued job finished or failed. Not for one quick test run or for CI after a push."
license: Apache-2.0
metadata:
  copyright: "Copyright 2026 TheUntale, https://github.com/theuntale/trunkline-harness"
---

# Long jobs: submit and exit

A waiting session pays for its whole context on every check. The job does not need it.

## Submit
1. Put all variants into one job with one manifest of expected outputs.
2. Run a small dry run or one variant first when a mistake would waste the whole batch.
3. Start it detached, in whatever queue the machine has, with logs in a file.
4. Write the collect note: job ID, where outputs land, how to tell success, what to do with the result. Put it where the next session reads it, and in your reply.
5. End the session. No sleeping, polling or watching. At most one scheduled wake-up at the expected finish.

## Collect (fresh session)
1. Read the note, the job state and the output manifest, then only the failing tail of the log.
2. Check outputs against the manifest: count, size, one opened sample. A job that reports success with missing files failed.
3. Post-process, commit what belongs in the repository.

## Failed or hung
Write the cause where the project keeps lessons, resubmit once with smaller parameters. A second failure goes to the owner. Do not stop processes you did not start.

## Done when
Every item of the manifest is accounted for as delivered or failed with a cause.

## Stop when
The job is submitted and the note written, or the second attempt failed.
