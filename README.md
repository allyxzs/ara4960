# Design Stationery Planner · ARA 4960

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4960/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4960/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Design Stationery Planner logo">

**Local design stationery planner with goals, tasks, deadlines and on-device reminders.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Local design stationery planner with goals, tasks, deadlines and on-device reminders. The demo is offline and deterministic: same input, same output, every time.

- A delivery date becomes a weekly number: pieces left divided by workshop weeks. Adjust the pace, never the sanding, the curing time or the rest day for hands and eyes.
- Good stationery is paper plus restraint: choose stock by hand feel, keep one type family, and proof names and dates out loud before printing the run.
- Progress is information, not pressure: a slower workshop week is data for the plan, and curing time and rest for hands and eyes come before speed to delivery.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, floor plans, home photos or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:49600> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Planned stationery pieces** = `24.0`
- **Already done** = `6.0`
- **Done per week** = `1.0`
- **Weeks in the plan** = `8.0`

Outputs:

- **Still to do**: `18.0`
- **Needed per week**: `2.25`
- **Projected by the deadline**: `14.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4960 demo
Design Stationery Planner
{"agent": "ara4960", "name": "Design Stationery Planner", "inputs": [24.0, 6.0, 1.0, 8.0], "result": [18.0, 2.25, 14.0, 25.0]}
$ ./bin/ara4960 calculate 24.0 6.0 1.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4960","port":49600}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your floor plans and home photos never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and floor plans and home photos stay on this device only. Respect design copyright; use commercial plans under their licence. Structural, electrical and gas work belongs to licensed professionals. Good stationery is paper plus restraint: choose stock by hand feel, keep one type family, and proof names and dates out loud before printing the run.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (49xx · Design, Objects & Interiors).
