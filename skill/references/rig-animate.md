# Rigging, animation and motion

Source: docs.meshy.ai/api/v2/{rigging, rigging-check, animation, text-to-motion, video-to-motion}.

## Rigging Check — `POST /openapi/v2/rigging/check` · 1 credit

Cheap pre-flight before a rig. `input_task_id` (a SUCCEEDED task with a model).

Output: `riggable` (bool), `animation_type` (`biped` \| `quadruped` \| `other` — send it to `rigging`), `animatable` (bool), `reasons` (`array`, e.g. `not_a_character`, `unsupported_body_type`, `multiple_subjects`, `has_base`, `not_standing`, `limbs_not_separated`, `facing_away`).

## Rigging — `POST /openapi/v2/rigging` · 5 credits

`input_task_id` **xor** `model_url` (URL path must end `.glb`, or a GLB data URI; ≤400 MB from a URL, ≤100 MB as data URI — a local path also works through the CLI).

| Param | Default | Values |
|---|---|---|
| `animation_type` | `biped` | `biped` (humanoid) \| `quadruped` (four-legged) |
| `skeleton_template` | `mixamo` | `meshyrig`, `mixamo`, `ue5_mannequin`, `max_biped`, `unity_humanoid`, `maya_human_ik`, `blender_rigify_basic_human`, `cc5_hd_neutral_base`, `daz_genesis9` |
| `height_meters` | — | scale the rigged model; omit or `0` keeps its own size; negative → `400` |
| `include_fingers` | `false` | adds finger bones (Mixamo names with `meshyrig`); **fails on quad meshes** and on unsupported inputs, without charging |

Output: `rigged_character_glb_url`, `rigged_character_fbx_url`, `basic_animations`. Generate characters in T-pose/A-pose (`pose_mode`) with `meshy-t2.5` when you plan to rig with fingers. Rigged FBX keeps quads.

## Animation — `POST /openapi/v2/animations` · 3 credits per action

`rig_task_id` (required, SUCCEEDED rig, yours) plus **exactly one** of:

- `action_id` — one library clip; its `rig_type` must match the rig;
- `action_ids` — up to **10** distinct IDs joined in the given order into one file;
- `motion_task_id` — a Text to Motion / Video to Motion task clip (biped rigs only; use it within 3 days).

More than one, or none → `400`. `input_task_not_ready` / `input_task_unsupported` mean the rig isn't usable.

Optional `post_process` object for one extra file: `operation_type` `change_fps` \| `fbx2usdz` \| `extract_armature`, and `fps` `24` \| `25` \| `30` \| `60` (default 30). Output fields are `animation_glb_url`, `animation_fbx_url`, `processed_usdz_url`, `processed_armature_fbx_url`, `processed_animation_fps_fbx_url`.

Clip naming inside the file: the animation `key` with non-alphanumerics → `_` (e.g. `Big_Wave_Hello`); leading digit gets a `_` prefix. With `motion_task_id` the clip is named after the task ID (`018a…` → `_018a…`).

Browse clips: `GET /openapi/v2/animations/library` (`meshy animations library list`) — fields `action_id`, `name`, `key`, `category`, `sub_category`, `preview_url`, `rig_type`. Filter with `search`, `category`, `sub_category`. Quadruped animations work on any quadruped rig regardless of the animal its `category` names.

## Text to Motion — `POST /openapi/v2/text-to-motion` · 10 (prime) / 3 (swift) credits

- `prompt` required — describe the motion, not the character.
- `duration`: **2–10 s in 0.5 steps** (`3`, `4.5`); anything else → `400`.
- `mode`: `prime` (default, returns an FBX clip) \| `swift` (returns a BVH clip).
- Output: `motion_url`, `motion_format`, `duration_ms`, `mode`.

## Video to Motion — `POST /openapi/v2/video-to-motion` · 5 credits per second

- `video_url`: public `http(s)` URL or a base64 data URI whose media type is `video/*` or `application/octet-stream`; file ≤200 MB. Videos in the documented range 2–60 s; 5 credits per second, rounded (2.5 s → 13).
- Output: `motion_url`, `motion_format`, `duration_ms`.
- Play it on a biped rig with `POST /openapi/v2/animations` + `motion_task_id`.

## Typical chain

```bash
meshy rigging check create --input-task-id <image-to-3d-id> --wait
meshy rigging create --input-task-id <image-to-3d-id> --height-meters 1.8 --wait -o out/rig/
meshy animations library list --search wave --format json
meshy animations create --rig-task-id <rig-id> --action-id 28 --wait -o out/anim/
```

Guardrails: a rig task of another type is `400 input_task_unsupported`; an animation whose `rig_type` mismatches the rig is `400`; a `post_process` on a motion clip that only came back as GLB fails the task and refunds it.
