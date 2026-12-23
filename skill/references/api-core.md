# API v2 core: auth, tasks, errors, limits

Source: docs.meshy.ai/api/v2 (overview, quick-start, tasks, errors, rate-limits, webhooks, metadata, asset-retention, balance, usage).

## Shape of the API

- Base `https://api.meshy.ai`; every v2 route under `/openapi/v2/`, e.g. `POST https://api.meshy.ai/openapi/v2/text-to-3d`.
- `Authorization: Bearer msy_...` (keys: `https://www.meshy.ai/developers/keys`). Never call it from browser JavaScript — the key leaks. `GET /openapi/oauth/userinfo` (not under v2, needs a full-permission key) returns `sub` and `plan`.
- JSON in, JSON out. OpenAPI 3.1 spec: `https://docs.meshy.ai/api/v2/openapi.yaml` (JSON variant available).
- Creating tasks needs Pro or higher; Free returns `402 plan_upgrade_required`.

## Create → poll → download

1. `POST /openapi/v2/<endpoint>` returns `202` with the **task object** (not the result), `status: PENDING`, `output: null`, plus headers `Location: /openapi/v2/tasks/{id}` and `Retry-After`. (Text to 3D also keeps `result` = the task ID and points `Location` at `/openapi/v2/text-to-3d/{id}`.)
2. Repeat `GET /openapi/v2/tasks/{id}` after `Retry-After` seconds (5 if the header is absent) until the status is final. Polls count against the request rate limit.
3. On `SUCCEEDED`, download from `output` before `expires_at`.

Canonical loop (Python, from the quickstart, unchanged): create → `while task["status"] not in ("SUCCEEDED","FAILED","CANCELED")`: sleep `Retry-After` → `GET /tasks/{id}`. Guard the loop with a wall-clock cap (60 minutes is the documented advice) and remember the task keeps running after you stop watching.

## Task routes

| Call | Use |
|---|---|
| `GET /openapi/v2/tasks/{id}` | one task |
| `GET /openapi/v2/tasks?type=<type>&page_size=<1-100>` | list, newest first, `{"data": [...], "has_more": bool}`; default 10 per page |
| `GET /openapi/v2/tasks/{id}/stream` | SSE: full task object on change, repeated every 10 s while quiet, closes after a final status; errors arrive as `error` events with HTTP 200 |
| `DELETE /openapi/v2/tasks/{id}` | delete; `409 task_in_progress` while running |

There are **no per-endpoint read routes**: `GET /openapi/v2/image-to-3d/{id}` → `404 route_not_found`. v1 tasks are readable by the same ID (except Creative Lab).

## Task object

`id`, `type`, `status`, `progress` (0–100), `created_at`, `started_at`, `finished_at`, `expires_at` (all Unix ms), `preceding_tasks` (queue position while PENDING, `1` = next), `consumed_credits` (0 after a refund, `null` if unreadable), `task_error` (null unless FAILED), `input` (your request as sent), `output` (null until SUCCEEDED). Missing values are always `null`, never `0`/`""`; arrays are never null. New fields can appear — ignore what you don't use.

Statuses: `PENDING` → `IN_PROGRESS` → `SUCCEEDED` | `FAILED` (credits refunded) | `CANCELED` (unused on v2, treat as final).

## `type` values and their `output` fields

| `type` | `output` fields |
|---|---|
| `text-to-3d`, `-preview`, `-refine` | `model_urls`, `thumbnail_url`, `alpha_thumbnail_url`, `texture_urls`, `face_count`, `low_poly` |
| `image-to-3d` | `model_urls`, `thumbnail_url`, `thumbnail_urls`, `texture_urls`, `target_polycount`, `face_count`, `low_poly` |
| `multi-image-to-3d` | same as image-to-3d |
| `retexture`, `remesh` | `model_urls`, `thumbnail_url`, `texture_urls` |
| `convert`, `resize` | `model_urls`, `texture_urls` |
| `uv-unwrap`, `model-edit` | `model_urls`, `thumbnail_url` |
| `rig` | `rigged_character_glb_url`, `rigged_character_fbx_url`, `basic_animations` |
| `rig-check` | `riggable`, `animation_type`, `animatable`, `reasons` |
| `animate` | `animation_glb_url`, `animation_fbx_url`, `processed_usdz_url`, `processed_armature_fbx_url`, `processed_animation_fps_fbx_url` |
| `text-to-motion` | `motion_url`, `motion_format`, `duration_ms`, `mode` |
| `video-to-motion` | `motion_url`, `motion_format`, `duration_ms` |
| `text-to-image`, `image-to-image` | `image_urls` |
| `print-multi-color` | `model_urls` (with a `3mf` key) |
| `print-analyze` | `printability` |
| `print-repair` | `model_urls`, `thumbnail_url`, `print_repair_report` |
| `print-split` | `model_urls`, `thumbnail_url`, `part_count` |
| `relief` | `model_urls`, `texture_urls`, `depth_map_url`, `thumbnail_url` |

`model_urls` keys seen: `glb`, `fbx`, `obj`, `mtl`, `usdz`, `stl`, `3mf`. `texture_urls` entries carry `base_color`, `metallic`, `normal`, `roughness`, `emission`.

## Request errors

Body: `{"type", "code", "message", "doc_url", "param"?}`. Branch on `code`/`type`, not `message`.

| HTTP | Codes you will actually meet | Action |
|---|---|---|
| 400 | `parameter_missing`, `parameter_unknown`, `parameter_invalid_type`, `parameter_invalid_value`, `parameter_out_of_range`, `parameters_conflict`, `request_body_invalid`, `request_invalid` | fix the request; `param` names the field |
| 400/404 | `input_task_not_found`, `input_task_not_ready`, `input_task_expired`, `input_task_unsupported`, `input_download_failed`, `input_file_invalid` | fix or re-create the input task; make URLs public |
| 400 | `model_not_available`, `metadata_invalid` | use a live model; fix the header |
| 400/403 | `moderation_blocked`, `moderation_blocked_nsfw`, `moderation_blocked_ip_filtering` | change prompt/images |
| 401 | `api_key_missing`, `api_key_invalid` | fix credential |
| 402 | `insufficient_credits`, `credit_limit_reached`, `plan_upgrade_required` | top up or upgrade; do not retry |
| 403 | `ip_not_authorized`, `scope_not_granted`, `team_access_denied`, `access_denied` | fix allowlist/permissions |
| 404 | `task_not_found`, `route_not_found` | wrong ID, or v1 read route |
| 409 | `task_in_progress` | wait, then delete |
| 422 | `input_file_invalid` | invalid GLB etc. |
| 429 | `rate_limit_exceeded`, `pending_task_limit_reached`, `concurrent_task_limit_reached` | wait `Retry-After` (absent on pending-limit) |
| 5xx | `internal_error`, `service_unavailable` | back off and retry |

Text to 3D is the one endpoint that answers a request rejected before the key is read with only `{"message": "..."}`.

**Task failures** carry `task_error {type, code, message, doc_url}` where `type` is `invalid_input` (fix the input), `timeout`, `service_unavailable` or `server_error` (retry a new task).

## Rate limits

- 20 requests/second (100 Enterprise).
- Concurrent tasks (= `PENDING` + `IN_PROGRESS`): Pro 10, Studio 60, Enterprise 100 default.
- Per team, not per key. `429` + `Retry-After` for RPS; `429 pending_task_limit_reached` has no `Retry-After`.

## Webhooks

Set the payload version to v2 on `https://www.meshy.ai/developers/webhooks`; every delivery carries the task object and header `Meshy-Webhook-Version: v2`. Respond below 400 within ~25 s (store first, work later), or the delivery is retried — up to 4 times for an `IN_PROGRESS` update, up to 9 for a final status; 20 consecutive failed updates can deactivate the webhook. Deliveries may arrive out of order or duplicated: dedupe on (`id`, `status`).

## Metadata

Send `X-Meshy-Metadata: user=alex@example.com,team=fab` on create (≤64 pairs, ≤8,192 bytes). Read back in `metadata` on usage records. Honoured only for Studio and Enterprise team keys; Creative Lab ignores it.

## Retention and money

- Output links are signed and die at `expires_at`: **3 days** after finishing, **14 days** for a Text to 3D task on a Studio team, never expires on Enterprise. Delete tasks you don't need; `DELETE` while running returns `409`.
- `GET /openapi/v2/balance` → `balance`, `monthly_credits`, `permanent_credits`, `monthly_resets_at`.
- `GET /openapi/v2/usage/tasks` → `{data, has_more}` with `task_id`, `endpoint`, `status`, `created_at`, `finished_at`, `consumed_credits`, `api_key_name`, `metadata`. Filters: `start_time`/`end_time` (ISO date or ms), `endpoints` (comma list, e.g. `text-to-3d,image-to-3d`), `status`, `sources` (`api`|`web`|`agent`), `page_num`, `page_size`, `sort_by` (`-created_at`|`+created_at`).

## Common mistakes

1. Reading results from the create response.
2. Using v1 read routes or v1 field names (v2 puts results in `output`, your request in `input`).
3. Polling without honouring `Retry-After`.
4. Re-creating after a timeout instead of listing tasks.
5. Downloading after `expires_at`.
6. Using Text to Image for a physical object (it returns images; Image to 3D returns a mesh).
7. Sending both `texture_prompt` and `texture_image_url`.
