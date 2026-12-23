---
name: meshy-3d
description: "Generate textured 3D models, rigs, and print files."
version: 0.1.0
author: Hermes
license: MIT
metadata:
  hermes:
    tags: [3D, Assets, Rigging, 3D-Printing, Meshy]
---

# Meshy 3D Generation

Turns a prompt or a photo into a textured 3D model, then retextures, remeshes, resizes, converts, rigs, animates, and prepares it for 3D printing. Three front doors reach the same API: the `meshy` CLI (npm `meshy-cli`, Node.js 22/24), the remote MCP server, and raw HTTPS calls to Meshy API v2. It does not cover Creative Lab keychain/figure products (v1-only), and it never signs in or spends credits on its own — the user approves the sign-in and the paid task.

**Load a reference before answering anything specific.** This file carries only the mental models that apply to every Meshy job; parameters, enums, credits and error codes live in `references/`.

## When to Use

- "Make me a 3D model of …", "turn this photo into a 3D model", "low-poly game asset"
- "Rig this character", "animate it walking", "motion from this video"
- "Retexture / remesh / convert to FBX / resize to 1.8 m / unwrap the UVs"
- "Make it printable", "split it into parts", "multi-color 3MF for a Bambu printer"
- "How many credits is …", "why did my Meshy task fail", "how do I poll a Meshy task"

## Prerequisites

- **Node.js 22 or 24 + npm** for the CLI: `npm install -g meshy-cli`. npm ships a native binary as an optional dependency, so never install with `--omit=optional`.
- **Plan:** creating tasks through the API or CLI needs Pro or higher; a Free account signs in but generations return `402`. The **remote MCP server works on any plan**.
- **Credential, one of:** `meshy auth login` (device code — works over SSH and in containers, `MESHY_CLI_NO_BROWSER=1` stops the browser open), `export MESHY_API_KEY=msy_...`, or `--api-key-file <path>`. Precedence: `MESHY_API_KEY` → `--api-key-file` → stored sign-in.
- **Headless hosts:** a locked keychain blocks sign-in; set `MESHY_KEYRING=file`.

## How to Run

Every command goes through the `terminal` tool. Cheapest first:

```bash
meshy doctor                          # setup check, no API call, no credits
meshy balance get                     # credits left
meshy make "a low-poly treasure chest" --dry-run   # prints request + estimated_credits, sends nothing
meshy make "a low-poly treasure chest" -o out/chest/
```

`meshy make` runs one task (prompt → Text to 3D, image path/URL → Image to 3D) with 4K PBR textures and GLB, waits up to 600 s (default), then saves `model.glb`, `thumbnail.png` and `meta.json` in the folder. Cap the spend with `--max-credits 30`. On any `create`, `--dry-run` prints the exact request body and sends nothing (the human-readable form also shows `estimated_credits`).

In a pipe, script or agent, the CLI prints JSON (`--format json` forces it): read the new task from `result.submission.task_id`, the finished task from `result.task`, and the command's own success from `ok`.

## Quick Reference

| Job | CLI | API v2 endpoint | Credits |
|---|---|---|---|
| Model from text | `meshy text-to-3d create --prompt …` | `POST /openapi/v2/text-to-3d` | 20–35 |
| Model from one photo | `meshy image-to-3d create --image-url …` | `POST /openapi/v2/image-to-3d` | 20–35 |
| Model from 1–4 photos | `meshy multi-image-to-3d create` | `POST /openapi/v2/multi-image-to-3d` | 20–35 |
| New texture | `meshy retexture create` | `POST /openapi/v2/retexture` | 10 (15 at 8K) |
| Shape edit from a sentence | `meshy model-edit create` | `POST /openapi/v2/model-edit` | 20 |
| Remesh / UV unwrap | `meshy remesh create` / `meshy uv-unwrap create` | `POST /openapi/v2/remesh`, `/uv-unwrap` | 5 |
| Convert / resize | `meshy convert create` / `meshy resize create` | `POST /openapi/v2/convert`, `/resize` | 1 |
| Rig / check rig | `meshy rigging create`, `meshy rigging check create` | `POST /openapi/v2/rigging`, `/rigging/check` | 5 / 1 |
| Animate | `meshy animations create` | `POST /openapi/v2/animations` | 3 per action |
| Motion from text / video | `meshy text-to-motion create`, `meshy video-to-motion create` | `POST /openapi/v2/text-to-motion`, `/video-to-motion` | 10, 3 / 5 per sec |
| Image generation | `meshy text-to-image create`, `meshy image-to-image create` | `POST /openapi/v2/text-to-image`, `/image-to-image` | 3–12 |
| Print check/repair/split | `meshy print analyze create`, `print repair create`, `print split create` | `POST /openapi/v2/print/analyze`, `/print/repair`, `/print/split` | free, 10, 10 |
| Print in color | `meshy print multi-color create` | `POST /openapi/v2/print/multi-color` | 10 |
| Bas-relief from a photo | `meshy relief create` | `POST /openapi/v2/relief` | 20 |
| Read / wait / download | `meshy tasks get\|wait\|stream\|list\|delete`, `meshy download <id> -o dir/` | `GET /openapi/v2/tasks…` | free |
| Credits and usage | `meshy balance get`, `meshy usage tasks list` | `GET /openapi/v2/balance`, `/usage/tasks` | free |

Any API call without a CLI command: `meshy api GET /v2/balance`. Every flag is the request field in kebab-case (`texture_model` → `--texture-model`); `--dry-run` prints the request without sending it, and `meshy schema <command>` gives the full schema.

## Procedure

1. **Ask what the asset is for** when it isn't stated — a game character to rig, a product render, and a 3D print each need a different `ai_model`/`texture_model` pair (`references/models-and-credits.md`).
2. **Dry-run first.** `meshy <command> create … --dry-run` prints the request body (and, in pretty output, a credit estimate) before anything is sent.
3. **Create, and pass `--wait -o <dir>`** when the session can afford to wait; otherwise create, then `meshy tasks wait <id> --timeout 3600 -o <dir>`.
4. **Save every file immediately.** Output links die at `expires_at` (3 days, 14 on a Studio team; `null` on Enterprise).
5. **Inspect before delivering:** `meshy inspect model <file> --format json` reports size in meters, lowest point, triangle count, texture sizes, skeleton and animations — offline, no credits.
6. **Deliver on Telegram** with `MEDIA:/absolute/path/model.glb` (images as photos, videos inline).
7. **Chain tasks by ID, not URL.** Downstream endpoints take `input_task_id` (or `output.low_poly.id`) so UVs, quads and normal maps survive; a URL re-download loses them.

## Core Mental Models

- **Async everywhere.** A create returns `202` with the task object (`PENDING`, `output: null`); results appear later in `output`. Read tasks only on `GET /openapi/v2/tasks/{id}` — per-endpoint read routes return `404 route_not_found`. Wait `Retry-After` seconds between polls (5 if absent).
- **Two models make one model.** `ai_model` builds the mesh, `texture_model` paints it, and `texture_model` is required on any textured request (no default); image generation uses a third family (`nano-banana*`, `gpt-image-*`).
- **One call beats preview+refine.** `mode: preview|refine` is deprecated and stops working 2027-03-15; send `texture_model` instead of `mode`.
- **Quad vs triangle decides what you can do next.** `meshy-t2`/`meshy-t2.5` produce triangles only; `meshy-t3-preview` produces quads by default (`target_polycount` then counts quads); GLB/STL/USDZ/3MF always store triangles, OBJ/FBX keep quads.
- **Branch on `code` or `type`, never on `message`.** `402 plan_upgrade_required` and `429 pending_task_limit_reached` mean "stop and change plan/pace", not "retry".
- **Never re-create after an uncertain create.** Each create costs credits again; exit code `10` means "the task may exist" — list tasks and reuse it.

## Pitfalls

- **Reading the result from the create response** — it only holds the task; poll or stream.
- **Resending a create after a timeout** — duplicate task, duplicate charge. `--operation-id <id>` replays the recorded outcome instead (`request_id` on the MCP server).
- **`texture_prompt` and `texture_image_url` together** → `400 parameters_conflict`.
- **A pair the texture model can't honour** (`enable_pbr` or `4k` with `meshy-n1`, `texture_prompt` with `meshy-n1`) → `400`.
- **`geometry_resolution: "4k"` for print work** — often fails printability checks and is too large for slicers; keep `standard`/`2k`.
- **CLI/API models never appear in the web app** and expire in 3 days; always download with `-o`.
- **Free plan** gets `402 plan_upgrade_required` on API/CLI generation — use the remote MCP server instead.
- **`405`/`404` on a v1 path** — v1 endpoints with a v2 version stop working 2027-03-15; move paths to `/openapi/v2/`.
- **`meshy-n1` on a quad remesh** → `400`; quads from `meshy-t3-preview` are fine.

## Verification

```bash
meshy --version && meshy doctor && meshy balance get
```

`doctor` reports `ok: true` with per-check detail (CLI version, detected agent, config dir, credentials, network) and spends nothing; `balance get` returning a numeric `balance` proves the credential works end to end.

## References

Load on demand with `skill_view(name="meshy-3d", file_path="references/<file>")`.

| File | Load this when … |
|---|---|
| `references/agent-paths.md` | choosing CLI vs remote MCP vs API, installing, signing in, Hermes MCP wiring, CLI flags/exit codes/JSON shape |
| `references/api-core.md` | writing code against API v2: auth, task lifecycle, tasks routes, error codes, rate limits, webhooks, metadata, retention, balance/usage |
| `references/models-and-credits.md` | picking `ai_model`/`texture_model` for a project, low-poly, or quoting a credit cost |
| `references/generate-3d.md` | text-to-3D, image-to-3D, multi-image, retexture, model-edit parameters and limits |
| `references/mesh-ops.md` | remesh, convert, resize, UV unwrap, low-poly model reuse |
| `references/rig-animate.md` | rigging check, rigging, animation library, text-to-motion, video-to-motion |
| `references/printing.md` | printability analysis/repair, auto split, multi-color 3MF, relief |
| `references/images.md` | Text to Image / Image to Image models, aspect ratios, multi-view inputs |
