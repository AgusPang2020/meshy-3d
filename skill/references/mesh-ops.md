# Mesh ops: remesh, convert, resize, UV unwrap

Source: docs.meshy.ai/api/v2/{remesh, convert, resize, uv-unwrap, models}. All four take `input_task_id` **xor** `model_url` (neither → `parameter_missing`, both → `parameters_conflict`).

## Remesh — `POST /openapi/v2/remesh` · 5 credits

| Param | Default | Values |
|---|---|---|
| `topology` | `triangle` | `triangle` \| `quad` |
| `target_polycount` | 30000 | adaptive face target; ignored when `decimation_mode` is set |
| `decimation_mode` | — | 1 ultra, 2 high, 3 medium, 4 low |
| `target_formats` | `["glb"]` | `glb`,`obj`,`fbx`,`stl`,`usdz`,`blend`,`3mf` |
| `thumbnail_resolution` | 512 | |

- Output: `model_urls`, `thumbnail_url`, `texture_urls`.
- Refuses a `meshy-t3-preview` mesh. A quad target keeps quads in OBJ/FBX and bakes a fresh normal map when the source was a low-poly companion.
- Reach for a Smart Topology model instead when the goal is "low-poly from the start"; remeshing a Meshy 7.x high-poly mesh down is the fallback.

## Convert — `POST /openapi/v2/convert` · 1 credit

`target_formats` **required**: `glb`, `obj`, `fbx`, `stl`, `usdz`, `blend`, `3mf`. Output `model_urls`, `texture_urls`. FBX/USDZ/Blend keep a normal map; OBJ/STL/3MF don't. Use it to hand a repaired print model to a slicer as STL/3MF.

## Resize — `POST /openapi/v2/resize` · 1 credit

Send exactly one of:

- `resize_height` — metres, real height;
- `resize_longest_side` — metres;
- `auto_size: true` — estimate the object's real height and scale to it.

Plus `origin_at`: `bottom` (default) or `center`. Output `model_urls`, `texture_urls`. Keeps the UV layout and normal map of a low-poly companion.

A model that already knows its real size can get it at create time: `auto_size: true` on Text to 3D / Image to 3D / Multi-Image to 3D. (`resize_model` on the remote MCP server is the same 1-credit task; it accepts a Meshy task or a model made through that server.)

## UV Unwrap — `POST /openapi/v2/uv-unwrap` · 5 credits

No parameters beyond the input. Output `model_urls`, `thumbnail_url`. Generates fresh UVs and **drops the normal map**. Refuses a quad mesh, so it can't take a `meshy-t3-preview` model — remesh to triangles first. CLI only; the remote MCP server has no tool for it.

## Low-poly companion downstream behaviour

When the input is `output.low_poly.id`:

| Endpoint | Result |
|---|---|
| Retexture | keeps UVs + normal map; always PBR (except `meshy-n1` → base colour) |
| Resize / Convert (FBX, USDZ, Blend) | keeps normal map (OBJ/STL/3MF drop it) |
| Rigging, Rigging Check, Analyze Printability | works normally; rigged GLB/FBX keep the normal map |
| Remesh | new faces and UVs, fresh normal map in `texture_urls` (may not be inside the model file) |
| UV Unwrap | new UVs, **no** normal map |
| Model Edit, Multi-Color Print, Auto Split, Text to 3D refine | `400` |
| Repair Printability | removes the normal map (repair strips textures) |

## Format and size ground rules

- GLB, STL, USDZ and 3MF store triangles; only OBJ and FBX keep quads.
- `model_url` inputs must be publicly fetchable (no cookies, no auth); a signed Meshy link dies at `expires_at`, so send `input_task_id` instead.
- Large inputs: files >100 MB must be binary FBX 7.1+ or non-Draco GLB, and ≤8,000,000 faces (`model has too many faces …` → Remesh first). A data URI holds a GLB of ≤100 MB; a URL may serve up to 400 MB.
