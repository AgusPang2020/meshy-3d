# Agent paths: CLI, remote MCP, or API

Source: docs.meshy.ai/api/cli, /api/remote-mcp, /api/ai. CLI facts re-checked against meshy-cli 1.2.0 on Linux.

## Pick the path

| | `meshy` CLI | Remote MCP server | API v2 direct |
|---|---|---|---|
| Runs | On this host | On Meshy's servers | Wherever your code runs |
| Install | `npm install -g meshy-cli` | add server URL | nothing |
| Signs in with a Meshy account | yes | yes (OAuth) | no, API key |
| Generates on the Free plan | no (`402`) | yes | no |
| Models show in the Meshy web app | no | yes | no |
| Saves files to this host | yes | no (returns links) | no (you download) |
| Shell scripts, CI, agents | yes | no | yes |
| UV unwrap, 3D-print prep, Creative Lab, delete task | yes | no | yes |

Default for a Hermes session with `terminal` access: **the CLI**. Reach for API v2 when the job is "write an integration"; reach for remote MCP only when the account is on Free or the host cannot run Node.

## CLI install and sign-in

```bash
npm install -g meshy-cli      # provides `meshy` and `meshy-cli`; Node 22 or 24
meshy --version               # 1.2.0 here; 1.0+ talks API v2, 0.x talks v1
meshy doctor                  # setup check, no API call
meshy auth login              # device code: prints link + code, waits ~10 min
meshy auth status             # which credential is in effect, and whose
```

- `meshy auth login` never opens a local port, so it works over SSH, in containers and in CI. `MESHY_CLI_NO_BROWSER=1` stops the browser launch.
- Credentials: `~/.config/meshy/credentials.v2.json` (mode 600), encrypted with a key from the OS keychain, or from a file beside it when no keychain exists. `MESHY_KEYRING=file` forces that fallback when a locked keychain blocks sign-in.
- `MESHY_API_KEY` beats the stored sign-in; so does `--api-key-file`. `meshy auth login --with-key msy_...` stores a key as a sign-in. `--profile <name>` picks a second sign-in (`--profile` is refused when a key supplies the credential).
- China site: `meshy auth login --region cn` (server `https://mcp.meshy.cn/mcp`, API `https://api.meshy.cn`); `--region global` switches back.
- Creative Lab commands take an API key only.

## `meshy make` — one-command model

```bash
meshy make "a lovely baby husky" --dry-run     # prints request + estimated_credits
meshy make "a lovely baby husky" -o out/husky/
meshy make ./cat.png -o out/cat/ --max-credits 30 --timeout 1200
```

Always 4K PBR textures and GLB; `-o dir/` writes `model.glb`, `thumbnail.png`, `meta.json`; `-o car.glb` writes just that file. Defaults: `--timeout 600`. Default `--format` is `pretty` on a terminal and `json` everywhere else.

## Verified command list (meshy-cli 1.2.0)

Every endpoint is a command named after its path; flags are field names in kebab-case.

```text
meshy text-to-3d create | image-to-3d create | multi-image-to-3d create
meshy retexture create | remesh create | convert create | resize create
meshy uv-unwrap create | model-edit create | relief create
meshy rigging create | rigging check create
meshy animations create | animations library list
meshy text-to-motion create | video-to-motion create
meshy text-to-image create | image-to-image create
meshy print analyze create | print repair create | print split create | print multi-color create
meshy tasks get <id> | list | wait <id> | stream <id> | delete <id>
meshy balance get | usage tasks list | download <id> -o <path>
```

Helpers: `meshy schema` (list commands), `meshy schema <command>` (flags, JSON Schema, whether it may spend credits), `meshy catalog status|refresh` (which API reference the flags come from), `meshy inspect model <file> --format json` (offline measure: size, lowest point, triangles, texture sizes, skeleton), `meshy view`, `meshy slicer`, `meshy mesh prepare-print`, `meshy api <METHOD> /v2/<path>`.

## Flags that matter

| Flag | Effect |
|---|---|
| `--dry-run` | print the request, send nothing, no credits |
| `--wait` | wait for a final status after create |
| `-o, --output <dir\|file>` | save the task's files once `SUCCEEDED` |
| `--timeout <seconds>` | wait limit (default 600; 0 = single query) |
| `--max-credits <n>` | `make` refuses an estimate above this |
| `--operation-id <id>` | replay the recorded outcome of the same create instead of creating again |
| `--format json\|pretty\|ndjson` | output format |
| `--workspace <dir>` | confine written files to this directory |
| `--metadata k=v,k=v` | tag the task (W3C Baggage style) |
| `--profile <name>` | stored sign-in to use |
| `--api-key-file <path>` | read `MESHY_API_KEY` from a dotenv file |

Env: `MESHY_API_KEY`, `MESHY_REGION`, `MESHY_CATALOG=embedded` (freeze the embedded reference for reproducible runs), `MESHY_CONFIG_DIR`, `MESHY_KEYRING`, `MESHY_CLI_NO_BROWSER`, `HTTPS_PROXY`/`HTTP_PROXY`/`NO_PROXY`.

## JSON output and exit codes

```json
{"schema_version": "meshy.cli/v2", "command": "remesh.create", "ok": true,
 "result": {"task": {"id": "...", "status": "PENDING", "output": null},
            "submission": {"state": "accepted", "operation_id": "...", "task_id": "..."}},
 "error": null, "warnings": [], "meta": {"catalog": {"source": "remote"}}}
```

Read a new task's ID from `result.submission.task_id` (`result.task` can be `null` after a timed-out wait). `ok` describes the command, not the task: `tasks get` on a `FAILED` task is still `ok: true`.

| Exit | Meaning |
|---|---|
| 0 | success |
| 1 | task failed/canceled while waiting, or other error |
| 2 | invalid flags |
| 3 | authentication failed, no credential, or missing permission |
| 4 | API rejected the request (400/422) |
| 5 | not found (404) |
| 6 | rate limited (429) |
| 7 | network error |
| 8 | timed out waiting; the task keeps running |
| 9 | not enough credits, or plan excludes the request (402) |
| 10 | create sent but outcome unknown — look it up, do NOT create again |
| 130 | Ctrl-C |

The CLI never resends a create on its own, so it cannot double-charge.

## Remote MCP server (Hermes wiring)

- URL `https://mcp.meshy.ai/mcp`, Streamable HTTP, OAuth sign-in on any plan.
- API-key alternative: header `Authorization: Bearer msy_...`. A key with an IP allowlist is refused with `403 ip_not_authorized`, and a permission-limited key fails with `scope_not_granted` (refused calls spend nothing).
- In Hermes, servers live under `mcp_servers:` in `~/.hermes/config.yaml` with `url:` + `headers:`, discovered at startup and exposed as `mcp_meshy_<tool>`. Prefer `manage_connections` to add it; adding or removing a server needs a restart.
- Tools (no `meshy_` prefix on the remote server): `get_balance`, `get_account`, `get_task`, `list_tasks`, `text_to_3d_preview`, `text_to_3d_refine`, `image_to_3d`, `multi_image_to_3d`, `texture_model` (retexture), `remesh_model`, `check_rigging`, `rig_model`, `animate_model`, `list_animations`, `text_to_motion`, `text_to_image`, `image_to_image`, `image_to_relief`, `create_upload`, `download_model`, `resize_model`.
- Server-only behaviour: no local file reads (`create_upload` → PUT, images ≤20 MB, models ≤100 MiB, upload within 15 min, use within 24 h, 100 files/2 GB per day); `download_model` returns a link; `get_task` accepts `wait_seconds` up to 45; generation tools take `request_id` (same UUID within 30 days replays the first task free); `auto_size` and `origin_at` are available on the generation tools.
- Not on the server — use the CLI: UV unwrap, 3D-print analyze/repair/split/multi-color, Creative Lab, converting a non-Meshy file, resizing from a URL, deleting tasks, team usage.

## Troubleshooting headline

`EEXIST` on install → the other package is present (`npm uninstall -g @meshy-ai/cli`). "binary is missing" → npm skipped optional deps, reinstall without `--omit=optional`. Wrong account → `meshy auth status`. Unknown flag → `meshy catalog refresh` then `meshy schema <command>`. 0.x commands missing → `npm install -g meshy-cli@latest`.
