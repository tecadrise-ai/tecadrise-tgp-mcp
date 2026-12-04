# TGP reference

Full reference for the CLI, the response envelope, templates, gates, the canvas, the HTTP API and MCP. For an overview see the [README](../README.md).

## CLI reference

All commands print one JSON envelope on stdout. Add `--pretty` for a human readable view.

| command | what it does |
|---|---|
| `tgp templates` | list templates (from `TGP_WORKFLOWS`, `TGP_TEMPLATES`, `$TGP_HOME/workflows`, and the project `workflows/`, first name wins) |
| `tgp start <template> [--param k=v]... [--title "..."] [--worker id]` | create a run, claim and return stage 1 tasks |
| `tgp next <run> [--worker id]` | return your current task(s), claiming open ones. Idempotent |
| `tgp done <run> <task> --result "..." [--output k=v]... [--artifact path]...` | report done, the engine evaluates the gates |
| `tgp fail <run> <task> --error "..."` | report that the task cannot be done |
| `tgp skip <run> <task> --reason "..."` | skip a task the template marks `skippable` |
| `tgp heartbeat <run> <task>` | extend the lease (default 600 s) |
| `tgp status <run>` | read only: open tasks and history of unlocked stages |
| `tgp runs` | list runs |
| `tgp approve <run> <task> [--note]` / `tgp reject <run> <task> [--note]` | human decision on a manual gate |
| `tgp retry <run> <task>` | human: reset a failed task to pending |
| `tgp pause <run>` / `tgp resume <run>` / `tgp abort <run> [--reason]` | human run controls |
| `tgp validate <file.yaml>` | validate a template |
| `tgp serve [--port 8787] [--host 127.0.0.1]` | REST API, SSE and canvas |
| `tgp mcp` | stdio MCP server exposing the agent commands as tools |
| `tgp notify-test` | fire a sample desktop notification (Windows toast, see Windows: Notifications) |

Environment: `TGP_HOME`, `TGP_WORKER` (default worker id, otherwise `agent`), `TGP_PORT` (serve port, default 8787), `TGP_PUBLIC_URL` (canvas base URL put in responses, default `http://localhost:<port>`), `TGP_WORKFLOWS` (extra workflow dirs, a list separated by `;` on Windows and `:` elsewhere; `TGP_TEMPLATES` is the older name and still works), `TGP_SHELL` (shell for `command` gates that do not set `shell:`, default `bash`, `cmd` on Windows). `$TGP_HOME/config.json` can hold `{"port": 8788, "public_url": "..."}` instead of the env vars; env vars win. `TGP_NOTIFY=0` turns desktop notifications off (`"notify"` in config.json picks which events toast).

Exit codes: 0 ok, 1 rejected or error, 2 usage error, 3 gate check failed.

### The envelope

```json
{
  "tgp": 1, "run_id": "dummy-12-k3x9qa", "title": "...", "template": "dummy-12",
  "state": "work",
  "tasks": [ { "task_id": "...", "title": "...", "description": "...", "done_when": "...", "status": "in_progress",
               "stage": 2, "lane": 1, "attempts": 0, "max_attempts": 3, "gates": ["..."], "outputs_required": [],
               "lease_expires_at": "...", "report_with": "tgp done ... --result \"<evidence>\"" } ],
  "progress": { "completed": 1, "skipped": 0, "failed": 0, "total": 12, "stage": 2, "stages_total": 11, "percent": 8 },
  "instruction": "Do ONLY these task(s) now: ...",
  "canvas_url": "http://localhost:8787/r/dummy-12-k3x9qa"
}
```

`state` is one of `work`, `wait` (open work is held by another worker), `awaiting_approval`, `paused`, `blocked`, `done`, `aborted`, `gate_failed` (your report failed its gates, see `report`), `rejected` (the command was refused, see `error`). A `done` response also carries `report: {task_id, status, accepted, gate_failed, gate_results}`. Waiting states carry `retry_after_s`. Errors are always `{code, message, hint}`.

Workers: without `--worker` the caller claims every open task of the stage. With `--worker <id>` each worker claims one task at a time, so several agents can work the lanes of a parallel stage. Tasks are leased; an expired lease puts the task back to pending.

## Templates

```yaml
id: my-flow
title: My flow
params:
  workdir: { default: "{{tmp}}/my-flow/{{run_id}}" }
  site:    { required: true, description: Site to crawl }
settings: { stop_on_fail: true, max_attempts: 3, lease_s: 600 }
stages:
  - title: Fetch
    tasks:
      - id: fetch
        title: Download the page
        description: Save {{site}} to {{workdir}}/page.html
        done_when: page.html exists and is not empty
        outputs: [bytes]
        gates:
          - { type: file_exists, path: "{{workdir}}/page.html", min_bytes: 200 }
  - title: Two lanes in parallel
    tasks:
      - { id: a, title: Lane A, gates: [ ... ] }
      - { id: b, title: Lane B, skippable: true, gates: [ ... ] }
```

Task fields: `id`, `title`, `description`, `done_when`, `skippable`, `max_attempts`, `outputs` (required `--output` keys), `gates`. A flat `tasks:` list (one task per stage) also works.

Substitutions in descriptions and gates: `{{workdir}}`, `{{run_id}}`, `{{tgp_home}}`, `{{tmp}}` (the OS temp dir: `/tmp` on Linux, `%TEMP%` on Windows), any param as `{{name}}` or `{{params.name}}`, and `{{tasks.<id>.outputs.<key>}}` / `{{tasks.<id>.result}}` of a completed earlier task. `tgp validate` checks that output refs point at earlier stages and declared outputs.

## Gate reference

Every gate accepts optional `label` and `hint` (shown to the agent on failure). Relative paths resolve against the workdir.

| type | keys | passes when |
|---|---|---|
| `file_exists` | `path`, `min_bytes`, `kind` (file, dir, any) | path exists, is the right kind, and has at least `min_bytes` |
| `glob_count` | `pattern`, `cwd`, `min`, `max`, `eq`, `include_dirs` | number of matches is in range. Supports `*`, `**`, `?`, `[]`, `{a,b}` |
| `json_has_keys` | `path`, `keys`, `equals` | file is valid JSON, has every key (dotted paths allowed), and `equals` values match (numbers and strings compare loosely). A UTF-8 BOM is ignored |
| `regex_in_file` | `path`, `pattern`, `flags`, `min_matches` | pattern matches at least `min_matches` times (default 1). CRLF is read as LF and a BOM is ignored |
| `command` | `run`, `cwd`, `timeout_s` (60), `expect_exit` (0), `shell` | `run` exits with `expect_exit` inside the timeout. `shell` is `node` (run is a Node.js script, the portable choice), `bash`, `sh`, `cmd`, `powershell`, `pwsh` or `default` (`TGP_SHELL`, else bash on Linux and macOS, cmd on Windows; on Windows `bash` means Git Bash, never WSL). The cwd is the workdir. Output is logged to `runs/<id>/logs/` and shown on the canvas. Env: `TGP_RUN_ID`, `TGP_TASK_ID`, `TGP_WORKDIR`, `TGP_RESULT` |
| `media_duration` | `path`, `min_s`, `max_s` | `ffprobe` duration is within range. ffprobe is optional: without it this gate fails with a clear message and its test is skipped |
| `result_matches` | `pattern`, `flags` | the agent's `--result` text matches |
| `manual` | `prompt` | a human approves (canvas or `tgp approve`). Runs after all automatic gates passed; the task waits in `awaiting_approval` |

A failed gate keeps the task `in_progress`, increments `attempts`, and returns `gate_failed` with each gate's detail and hint. At `max_attempts` (default 3) the task becomes `failed`; with `stop_on_fail` (default) the run is `blocked` until a human retries or skips it. A human `reject` on a manual gate counts as a failed attempt.

## The canvas

`tgp serve --port 8787` serves:

- `/` the run list (live).
- `/r/<run_id>` the canvas: stages flow top to bottom as rows (stage 1 at the top, down arrows between stages), parallel lanes side by side in their row, cards 300 to 420 px wide, locked stages dimmed, the open stage auto scrolls into view unless you scrolled in the last 5 seconds, card colors with a legend above the board: green for done, yellow for running, orange for awaiting approval, red for failed or stopped (a failed step, gate attempts used up, stop on fail, or a step still open when the run was aborted), plain for pending and locked; the status dot before each task title is green for running (blinking) and done, orange (blinking) for awaiting approval, red for failed or stopped and grey for pending and locked; run state chips follow the same colors; per task gate dots. Click a task for its description, gate results (with command output), result, outputs, artifacts, errors and its timeline. Banners for blocked, awaiting approval, paused and agent idle (no agent call for 5 minutes). Controls: pause and resume, abort, approve and reject, retry and skip failed tasks, copy link. Ctrl plus mouse wheel zooms, Ctrl+0 resets. Updates arrive over SSE within about 0.2 s of any CLI call, with a polling fallback.

The server binds to 127.0.0.1 by default; use `--host 0.0.0.0` only on a trusted network, there is no authentication.

### HTTP API

| method and path | |
|---|---|
| `GET /health` | `{ok, tgp_home, runs}` |
| `GET /api/v1/templates` | template list |
| `GET /api/v1/runs`, `POST /api/v1/runs {template, params, title}` | list, start |
| `GET /api/v1/runs/stream` | SSE of the run list |
| `GET /api/v1/runs/:id` | full human snapshot (all stages, locked ones flagged, events) |
| `GET /api/v1/runs/:id/agent?worker=` | the agent view (same as `tgp status`) |
| `GET /api/v1/runs/:id/events` | SSE, `event: snapshot` on every change |
| `GET /api/v1/runs/:id/logs/:file` | a command gate log |
| `POST /api/v1/runs/:id/{pause,resume,abort}` | run controls |
| `POST /api/v1/runs/:id/tasks/:task/{approve,reject,retry,skip}` | task controls, body `{note}` or `{reason}` |

Errors: `{"error": {"code", "message", "hint"}}` with a 4xx status.

## MCP

`tgp mcp` speaks MCP over stdio and exposes `tgp_templates`, `tgp_start`, `tgp_next`, `tgp_done`, `tgp_fail`, `tgp_skip`, `tgp_status`, `tgp_runs`. Human controls are deliberately not exposed. Example client config:

```json
{ "mcpServers": { "tgp": { "command": "tgp", "args": ["mcp"] } } }
```
