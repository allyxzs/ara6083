# Urban History & Heritage Chronicler · ARA 6083

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6083/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6083/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban History & Heritage Chronicler logo">

**Diary of walks through the historic center.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Diary of walks through the historic center. The demo is offline and deterministic: same input, same output, every time.

- Write the same corner in different seasons: the center changes, and so does your eye.
- Date every entry and keep guesses labeled as guesses, separate from what you saw.
- Progress is information, not pressure: a slower city week is data for the plan, and real life sets the pace before any deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your neighbors, your home or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60830> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Walks to record in the diary** = `52.0`
- **Already recorded** = `13.0`
- **Walks recorded per week** = `2.0`
- **Weeks of diary** = `12.0`

Outputs:

- **Still to record**: `39.0`
- **Needed per week**: `3.25`
- **Projected recorded**: `37.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara6083 demo
Urban History & Heritage Chronicler
{"agent": "ara6083", "name": "Urban History & Heritage Chronicler", "inputs": [52.0, 13.0, 2.0, 12.0], "result": [39.0, 3.25, 37.0, 25.0]}
$ ./bin/ara6083 calculate 52.0 13.0 2.0 12.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6083","port":60830}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Respect heritage sites, local rules and permits; in a crowd or any emergency, follow local authorities and call the emergency services. Date every entry and keep guesses labeled as guesses, separate from what you saw.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
