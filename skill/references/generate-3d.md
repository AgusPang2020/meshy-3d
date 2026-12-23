# Generating 3D: text, image, multi-image, retexture, edit

Source: docs.meshy.ai/api/v2/{text-to-3d, image-to-3d, multi-image-to-3d, retexture, model-edit}.

## Text to 3D — `POST /openapi/v2/text-to-3d`

One call makes the mesh and the texture. Required: `prompt`. A textured request also needs `texture_model`.

| Param | Type / default | Notes |
|---|---|---|
| `prompt` | string, required | ≤800 characters, longer → `400` |
| `texture_model` | string, required when textured | `meshy-7` \| `meshy-n1` \| `meshy-6-lite` |
| `should_texture` | bool, `true` | `false` = mesh only; ignores texture params |
| `ai_model` | string, `latest` | `latest`/`meshy-7.5`/`meshy-7.1`/`meshy-6-lite`/`meshy-6` (dying 2027-01-28) or `meshy-t2`, `meshy-t2.5`, `meshy-t3-preview`, `meshy-smart-topology-latest` |
| `geometry_resolution` | `standard` \| `2k` \| `4k` | 2k/4k need 7.5/7.1/`latest`; +5 credits |
| `should_remesh` | bool, `false` (`true` with 6-lite) | ignored by Smart Topology models |
| `decimation_mode` | 1 ultra … 4 low | replaces `target_polycount` when set |
| `topology` | `quad` \| `triangle` | quad default for T3 Preview, triangle otherwise |
| `target_polycount` | int | remeshed 100–300000 (30000); t2.5 100–30000 (15000); t2 100–15000 (4000); t3 quads 100–15000 (7500), triangles 100–30000 (15000) |
| `pose_mode` | `a-pose` \| `t-pose` | for characters; leave out otherwise |
| `texture_prompt` | string ≤800 | **xor** `texture_image_url`; both → `400 parameters_conflict`; `meshy-n1` refuses a prompt |
| `texture_image_url` | URL or data URI | with `meshy-n1` + `meshy-6`/`6-lite`, this is required |
| `enable_pbr` | bool, `false` | `meshy-7`/`meshy-6-lite` only |
| `texture_resolution` | `2k` \| `4k` \| `8k` | `2k` default |
| `remove_lighting` | bool, `true` | bakes lighting out of the texture |
| `target_formats` | `glb`,`obj`,`fbx`,`stl`,`usdz`,`3mf` | differs by endpoint: Text to 3D default `["glb","obj","fbx","stl","usdz"]`, Image/Multi-Image default `["glb"]` |
| `alpha_thumbnail`, `thumbnail_resolution` (512), `moderation`, `auto_size`, `origin_at` | | `origin_at` = `bottom` (default) or `center`; `auto_size` scales to estimated real height |
| `add_low_poly`, `low_poly_detail`, `low_poly_target_formats` | | see `models-and-credits.md` |

Deprecated: `mode: preview|refine` (stops 2027-03-15) with `preview_task_id`, and `model_type`. Don't write new code that uses them.

Output: `model_urls` (per format), `thumbnail_url`, `alpha_thumbnail_url`, `texture_urls`, `face_count`, `low_poly`.

## Image to 3D — `POST /openapi/v2/image-to-3d`

Send `image_url` **or** `input_task_id` (a SUCCEEDED Text to Image / Image to Image task that produced exactly one image; wins if both are sent).

- Image: JPG/JPEG/PNG/WebP, ≤20 MB, ≥32 px per side, ≤178,956,970 px total.
- `ai_model` is the only geometry setting; `model_type` is gone (`400`).
- Textured request needs `texture_model`; `target_formats` defaults to `["glb"]`.
- Extras: `image_enhancement` (`true`), `save_pre_remeshed_model` (`false`), `multi_view_thumbnails` (+~5 s, fills `output.thumbnail_urls`), `pose_mode`, `auto_size`, `origin_at`.

```json
{"image_url": "https://example.com/character.png",
 "ai_model": "meshy-t2.5", "target_polycount": 15000, "texture_model": "meshy-n1"}
```

## Multi-Image to 3D — `POST /openapi/v2/multi-image-to-3d`

`image_urls` (1–4, **front view first**, >4 → `400`) or `input_task_id` (Text to Image / Image to Image incl. multi-view).

- Same per-image limits as Image to 3D. With 7.5/`latest` the extra views may include top and bottom.
- **No Smart Topology model** (`400`); `texture_model` accepts only `meshy-7` or `meshy-n1`.
- `texture_image_urls` paints from 1–4 reference images.
- Views must show the same object in the same colours; disagreeing views give unpredictable geometry.

## Retexture — `POST /openapi/v2/retexture`

`input_task_id` **xor** `model_url`, plus `texture_model` (required: `meshy-7`, `meshy-n1`, `meshy-6-lite`).

- Guidance, exactly one of: `texture_prompt` (≤800), `texture_image_url`, `multiview_image_urls` (1–4, first = front).
- `uv_mode`: `auto` (default; keep usable UVs, regenerate otherwise) \| `preserve` (fails `model_insufficient_uv` when UVs cover <5% of the square) \| `regenerate`.
- `enable_pbr`, `texture_resolution` (`2k`/`4k`/`8k`), `remove_lighting`, `target_formats`.
- `meshy-n1`: 2K base colour only — no prompt, no PBR, no 4K/8K, ≤7,999,999 triangles; on multi-image, first image = front.
- Sending `input_task_id` keeps UVs and normal maps that a URL re-download would lose. 10 credits (15 at 8K).

## Model Edit — `POST /openapi/v2/model-edit`

Change a model's shape from a sentence. 20 credits, result is a **new untextured GLB with new face indices** (texture again afterwards).

- `input_task_id` or `model_url`; `prompt` required (spaces only → `parameter_missing`).
- Input mesh: untextured, ≤4,000,000 faces, ≤4,000,000 vertices; a `model_url` file must be watertight.
- `selection_face_indices`: 1–500,000 triangle indices; omit to edit the whole model. glTF is Y-up, so "top fifth of the model" is a Y-range filter.
- `reference_image_urls` allowed for guidance.
- Refuses a low-poly companion model (`400`) — edit the high-poly task instead.

## Chaining rules that bite

- Any endpoint taking `input_task_id` needs one of **your** tasks, `SUCCEEDED`, created with the API (CLI counts). Both `input_task_id` and `model_url` → `400 parameters_conflict`.
- `input_task_expired` means retention ran out (3 days) — re-create the input task.
- `input_download_failed` means the URL wasn't publicly fetchable; send a signed Meshy task ID or a data URI instead.
