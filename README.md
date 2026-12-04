<h1 align="center">TGP · Task Gate Protocol</h1>

<p align="center">
  <b>A gated, step-by-step workflow engine that keeps LLM agents on track.</b><br>
  YAML stages, engine-checked gates, a live web canvas for the human, and a CLI, HTTP API and MCP server for the agent.
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green">
  <img alt="Node.js 20+" src="https://img.shields.io/badge/node-%3E%3D20-339933">
  <img alt="MCP server" src="https://img.shields.io/badge/MCP-stdio-purple">
  <img alt="Version 1.0.0" src="https://img.shields.io/badge/version-1.0.0-blue">
  <img alt="One dependency" src="https://img.shields.io/badge/dependencies-1-brightgreen">
</p>

<p align="center">
  <a href="docs/demo/tgp-demo.mp4"><b>Watch the demo (1 min)</b></a> ·
  <a href="docs/REFERENCE.md">Reference</a> ·
  <a href="docs/AGENT_SKILL.md">Agent skill</a> ·
  <a href="docs/WINDOWS.md">Windows guide</a>
</p>

[![TGP canvas demo: an agent works through a gated blog workflow, a failed check gets retried, a human approves, and the run finishes](docs/demo/tgp-demo.gif)](docs/demo/tgp-demo.mp4)

---

## Table of contents

- [Overview](#overview)
- [Why TGP](#why-tgp)
- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Usage](#usage)
- [Writing a workflow](#writing-a-workflow)
- [Gates](#gates)
- [MCP](#mcp)
- [Project structure](#project-structure)
- [Testing](#testing)
- [Limitations](#limitations)
- [License](#license)

## Overview

TGP forces an LLM agent through a multi-step workflow in a fixed, gated order. A workflow is a YAML template of stages and tasks. The **engine, not the agent**, decides what is open, checks the work, and unlocks the next stage only when every task in the current stage passed its gates. The agent only ever sees the step(s) open right now. A human watches the run live on a canvas in the browser and can approve, pause, retry, skip or abort.

```console
$ tgp start dummy-12
{ "run_id": "dummy-12-k3x9qa", "state": "work", "tasks": [ { "task_id": "make_workdir", ... } ],
  "instruction": "Do ONLY these task(s) now: make_workdir. ..." }
```

## Why TGP

Agents asked to follow a ten-step procedure skip steps, do them out of order, claim success without evidence, and lose their place after a context reset. TGP turns the procedure into a state machine the agent has to talk to.

| Problem | What TGP does |
|---|---|
| Agent works ahead | **Hidden future:** responses never contain titles or details of locked stages |
| Steps done out of order | **Stage gate:** a stage opens only when every task of the previous one is completed or skipped |
| "Done" without evidence | **Engine-evaluated gates** check files, JSON, regexes, commands, media durations or the reported text |
| Silent failures | **Stop on fail:** a task that fails all attempts blocks the run until a human retries or skips it |
| Lost place after context reset | **Idempotent `next`:** `tgp next <run>` puts the agent back exactly where it was |
| No audit trail | **Append-only event log** of every call, report, gate result and human action, shown on the canvas |

## Features

- **YAML workflow templates** with stages, parallel lanes, params, output references and skippable tasks
- **Eight gate types**, from `file_exists` and `json_has_keys` to `command` and a human `manual` approval
- **Live canvas** in the browser with stage rows, gate dots, per-task timelines and run controls, updated over SSE
- **Three agent interfaces:** CLI (JSON envelope on stdout), REST API and an MCP server over stdio
- **Multi-agent lanes:** with `--worker <id>` each agent claims one task at a time, with leases
- **Windows toasts** when a step needs approval or a run is blocked
- **Zero build, one dependency:** plain Node.js ESM and the `yaml` parser, no native modules, no database
- **Docker image** for Linux, macOS or a server

## How it works

```mermaid
flowchart LR
    T["YAML template"] --> E["TGP engine"]
    A["Agent_llm<br/>CLI / MCP / HTTP"] -- "next / done / fail" --> E
    E -- "only the open step" --> A
    E --> G{"Gates<br/>files, JSON, regex,<br/>command, manual"}
    G -- fail --> A
    G -- pass --> U["Unlock next stage"]
    E --> S[("runs/<id>/run.json<br/>events.jsonl")]
    S --> C["Live canvas<br/>(human)"]
    C -- "approve / retry / skip / abort" --> E
```

| Live run canvas | Run list |
|---|---|
| ![TGP canvas, live run with gated stages and agent instruction](docs/screenshots/canvas.png) | ![TGP runs, live run list and templates](docs/screenshots/runs.png) |

## Tech stack

| Layer | Technology |
|---|---|
| Runtime | Node.js 20+ (22+ on Windows), plain JavaScript ESM, no build step |
| Templates | YAML (`yaml` parser, the only dependency) |
| Storage | One JSON file per run plus append-only `events.jsonl`, with a cross-process lock and atomic renames |
| Interfaces | CLI, REST + Server-Sent Events, MCP over stdio |
| UI | Static HTML canvas served by the built-in server |
| Notifications | Windows WinRT toasts through PowerShell |
| Tests | Node built-in test runner (`node:test`) |

## Getting started

### Requirements

- Node.js 20 or newer (22 or newer on Windows)
- `ffprobe` only if you use `media_duration` gates

### Install

```bash
git clone https://github.com/tecadrise-ai/tecadrise-tgp-mcp.git tgp && cd tgp
npm install
npm link            # puts tgp on PATH
tgp templates --pretty
```

On Windows, double-click `start.bat` to start the canvas server and `stop.bat` to stop it. Ports, toasts and workflow folders are covered in the [Windows guide](docs/WINDOWS.md).

### Docker

```bash
docker build -t tgp .
docker run -d --name tgp -p 8787:8787 -v tgp-data:/data tgp
```

Runs, `config.json` and your own workflows live in the `tgp-data` volume. Toasts are off in the container.

## Usage

```bash
tgp start dummy-12 --pretty          # returns only step 1
tgp serve --port 8787 &              # canvas at http://localhost:8787/r/<run_id>
tgp next <run_id>                    # the open step(s)
tgp done <run_id> <task_id> --result "what I did"
tgp approve <run_id> <task_id>       # manual gates, or click Approve on the canvas
```

To hand a run to an agent, give it [`docs/AGENT_SKILL.md`](docs/AGENT_SKILL.md) (or the snippet shown on the canvas) and the run id. Every command prints one JSON envelope; the full CLI, envelope and HTTP API are in the [reference](docs/REFERENCE.md).

Run data lives in `TGP_HOME` (default `~/.tgp`): `runs/<run_id>/run.json` (state), `events.jsonl` (event log) and `logs/` (command gate output).

## Writing a workflow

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
        gates:
          - { type: file_exists, path: "{{workdir}}/page.html", min_bytes: 200 }
```

The bundled `dummy-12` workflow shows every feature: mixed gates, a two-lane parallel stage, a manual approval and output references. Put your own templates in `~/.tgp/workflows` or in a folder listed in `TGP_WORKFLOWS`, and check them with `tgp validate <file.yaml>`.

## Gates

| Type | Passes when |
|---|---|
| `file_exists` | the path exists, is the right kind and has at least `min_bytes` |
| `glob_count` | the number of matches is in range |
| `json_has_keys` | the file is valid JSON with every key and matching values |
| `regex_in_file` | the pattern matches at least `min_matches` times |
| `command` | the command exits with `expect_exit` inside the timeout |
| `media_duration` | the `ffprobe` duration is within range |
| `result_matches` | the agent's `--result` text matches |
| `manual` | a human approves on the canvas or with `tgp approve` |

A failed gate keeps the task open and tells the agent exactly what is wrong. After `max_attempts` (default 3) the task fails and, with `stop_on_fail`, blocks the run. All keys are in the [gate reference](docs/REFERENCE.md#gate-reference).

## MCP

`tgp mcp` speaks MCP over stdio and exposes `tgp_templates`, `tgp_start`, `tgp_next`, `tgp_done`, `tgp_fail`, `tgp_skip`, `tgp_status` and `tgp_runs`. Human controls are deliberately not exposed to the agent.

```json
{ "mcpServers": { "tgp": { "command": "tgp", "args": ["mcp"] } } }
```

## Project structure

```text
tgp-mcp/
├── bin/tgp.js            # CLI entry point
├── src/                  # engine, gates, store, templates, HTTP server, MCP, notifier
├── web/                  # runs.html (run list) and canvas.html (run canvas)
├── workflows/dummy-12.yaml
├── test/                 # node:test suites
├── scripts/              # Windows PowerShell helpers (start, stop, port, toast)
├── docs/                 # reference, Windows guide, design notes, agent skill, demo
├── Dockerfile
├── PLAN.md               # the plan TGP was built from
└── start.bat, stop.bat, tgp.cmd
```

## Testing

```bash
npm test
```

The suites cover engine semantics (stage gate, hidden future, idempotent next, parallel lanes, stop on fail, max attempts, output refs, manual approval, pause and abort, leases), every gate type passing and failing, the HTTP and SSE server, the MCP wrapper, the notifier with a mocked sender, and an end-to-end CLI run of `dummy-12`. Design choices and deviations from the plan are in [docs/DESIGN.md](docs/DESIGN.md).

## Limitations

TGP cannot make an agent use it: an agent can ignore the tool and do whatever it wants in the shell. What TGP guarantees is narrower and still useful. The engine refuses to unlock or accept anything that did not pass its gates, and every skipped, failed or missing step is visible to the human on the canvas and in the event log. Pair it with an instruction to the agent ([`docs/AGENT_SKILL.md`](docs/AGENT_SKILL.md)) and with gates that check real outputs, not just the agent's words.

The server binds to `127.0.0.1` and has no authentication. Use `--host 0.0.0.0` only on a trusted network or behind an authenticating proxy.

## License

[MIT](LICENSE) © TecAdRise · [tecadrise.ai](https://tecadrise.ai)
