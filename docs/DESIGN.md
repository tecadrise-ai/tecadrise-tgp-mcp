# Design notes

Deviations from [PLAN.md](../PLAN.md) and the reasons for them.

- Plain JavaScript (ESM) instead of TypeScript, so it runs with no build step.
- Storage is a JSON file per run plus an append only `events.jsonl`, guarded by a cross process lock directory and atomic renames, instead of SQLite. Node 20 on this machine has no built in SQLite and native modules were ruled out.
- Gates of a `done` report run outside the lock, so a slow command gate does not freeze other workers.
- Unknown and locked task ids return the same `TASK_NOT_AVAILABLE` error so ids of future steps cannot be probed.
- No authentication, no secrets store, no plan editing at runtime, no agent runtime. The snapshot API is the human view and includes locked stages; agent facing commands never do.
