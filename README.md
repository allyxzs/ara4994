# Functional Home Office Curator · ARA 4994

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4994/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4994/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Functional Home Office Curator logo">

**functional home office curator with annotated selection, criteria, personal rankings and local recommendations.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

functional home office curator with annotated selection, criteria, personal rankings and local recommendations. The demo is offline and deterministic: same input, same output, every time.

- Rank by the home you actually have: materials on hand, minutes and floor plans on this device beat any global top-ten list.
- A home office works when the chair, screen and light agree: feet flat, screen at arm length, daylight from the side and cables off the floor.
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

Then open <http://127.0.0.1:49940> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (desk setups)** = `46.0`
- **Already ranked** = `11.5`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `9.0`

Outputs:

- **Still to rank**: `34.5`
- **Needed per week**: `3.83`
- **Projected ranked**: `29.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4994 demo
Functional Home Office Curator
{"agent": "ara4994", "name": "Functional Home Office Curator", "inputs": [46.0, 11.5, 2.0, 9.0], "result": [34.5, 3.83, 29.5, 25.0]}
$ ./bin/ara4994 calculate 46.0 11.5 2.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4994","port":49940}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your floor plans and home photos never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and floor plans and home photos stay on this device only. Respect design copyright; use commercial plans under their licence. Structural, electrical and gas work belongs to licensed professionals. A home office works when the chair, screen and light agree: feet flat, screen at arm length, daylight from the side and cables off the floor.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (49xx · Design, Objects & Interiors).
