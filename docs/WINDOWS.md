# TGP on Windows

Needs Node 22 or newer (Node 20 cannot expand the test glob under cmd) and git. Everything else is plain Node, no native modules.

Install (PowerShell, in the project folder, for example `C:\projects\tgp-mcp`):

```powershell
npm install
npm test
npm link            # puts tgp on PATH (tgp.cmd / tgp.ps1 in %APPDATA%\npm)
tgp --help
```

If `npm link` is not possible, use the `tgp.cmd` in the project folder instead (`.\tgp.cmd start dummy-12`), or add the folder to PATH.

Start and stop the canvas server (hidden, keeps running after the terminal closes, logs to `serve.log` and `serve.err.log` in the project, both git ignored). Double click `start.bat` / `stop.bat`, or from a terminal:

```powershell
start.bat -NoBrowser                                                            # same as scripts\start-server.ps1 -NoBrowser
stop.bat
powershell -ExecutionPolicy Bypass -File scripts\start-server.ps1               # starts it if needed, opens the run list
powershell -ExecutionPolicy Bypass -File scripts\start-server.ps1 -NoBrowser
powershell -ExecutionPolicy Bypass -File scripts\stop-server.ps1
```

Port: the scripts and `tgp serve` use `-Port`/`--port`, else `TGP_PORT`, else `"port"` in `%USERPROFILE%\.tgp\config.json`, else 8787. Canvas links in responses follow the same port unless `TGP_PUBLIC_URL` (or `"public_url"` in config.json) says otherwise. If another program already listens on 8787, the start script says so and starts nothing. Pick a free port once in the config file:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.tgp" | Out-Null
Set-Content "$env:USERPROFILE\.tgp\config.json" '{"port": 8788}'
```

If TecAdRiseBot runs on the same PC it already uses 8787, so set port 8788 as above.

Run a workflow:

```powershell
tgp templates --pretty
tgp start dummy-12 --title "My run"            # prints run_id, workdir and step 1
tgp next <run_id>
tgp done <run_id> <task_id> --result "what I did"
tgp approve <run_id> <task_id>                 # manual gates, or click Approve on the canvas
```

Where things live:

- Data: `TGP_HOME`, default `%USERPROFILE%\.tgp` (`runs\<run_id>\run.json`, `events.jsonl`, `logs\`).
- Workflows: the project `workflows\` folder, plus `%USERPROFILE%\.tgp\workflows`, plus any folders in `TGP_WORKFLOWS` (separate several with `;`, for example `$env:TGP_WORKFLOWS = "C:\work\flows;D:\more"`).
- Workdirs: whatever the template says. `dummy-12` uses `%TEMP%\tgp-dummy\<run_id>`; templates without a `workdir` param use `%USERPROFILE%\.tgp\work\<run_id>`.

Command gates: write new templates with `shell: node` so they work on Windows and Linux alike. Gates without `shell:` run in `cmd.exe` on Windows (set `TGP_SHELL=bash` to use Git Bash, or `powershell`). Windows PowerShell 5 writes a BOM with `-Encoding utf8`; the built-in file gates ignore it, so inline `shell: node` checks should strip it too (`.replace(/^\uFEFF/, '')`).

Notifications: when a step enters `awaiting_approval` (a manual gate), TGP pops up a native Windows toast in the bottom right corner: the run title, the step title and "needs your approval". It looks exactly like a TecAdRiseBot toast (plain title and text, the small app icon and name in the header, no large image or buttons). Clicking it opens `http://localhost:<port>/r/<run_id>`. By default it also toasts when stop on fail blocks a run (a step failed after all its attempts); a toast for a finished run is off by default. It fires from whichever process changed the run (CLI, server or MCP), so it works however the agent drives TGP, and only once per state change.

- Mechanism: the built-in WinRT `ToastNotificationManager`, called from Windows PowerShell 5.1 (`scripts\toast.ps1`) that a small detached, hidden node helper starts, so there is no extra npm dependency and the run never waits for it. It copies TecAdRiseBot: an AppUserModelID in the same `com.tecadrise.*` family (`com.tecadrise.tgp`, registered under `HKCU\Software\Classes\AppUserModelId` with the display name "TGP Task Gate" and the TecAdRise toast icon `resources\toast-icon.png` as the small header icon) and the same toast template Electron builds for TecAdRiseBot (`ToastText02`: title and body only, default duration). Windows Focus assist / Do not disturb can hide toasts; they still land in the notification center.
- Settings in `%USERPROFILE%\.tgp\config.json` (all optional, these are the defaults):

  ```json
  {"port": 8788, "notify": {"approval": true, "failed": true, "done": false}}
  ```

  `"notify": false` turns all toasts off, and so does the env var `TGP_NOTIFY=0`. `npm test` never shows toasts.
- `tgp notify-test` fires a sample toast and reports whether Windows accepted it. Every toast and any error is logged to `%USERPROFILE%\.tgp\notify.log`; a broken notifier only writes to that log and never fails or slows a run.
- On Linux and macOS notifications are a no-op apart from the log line.

From an agent on another machine: the CLI works on the local store only, so an agent elsewhere either

1. runs on this PC (Cursor, a terminal agent, or a remote shell) and calls `tgp` here, or
2. talks to the HTTP API: start the server with `-BindHost 0.0.0.0` (or put an authenticating proxy or tunnel in front, the server itself has no auth) and use `GET /api/v1/runs/<id>/agent` plus the `POST` endpoints listed under HTTP API, or
3. uses `tgp mcp` over a remote stdio transport (for example `ssh pc tgp mcp`).

Set `TGP_PUBLIC_URL` to the address the human opens so canvas links in responses are right.
