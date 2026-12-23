# Models and credits

Source: docs.meshy.ai/api/v2/models and /api/pricing.

## Two models make one model

`ai_model` builds the geometry, `texture_model` paints it. `texture_model` has **no default**: a request that makes a textured model without it returns `400`. Options a texture model doesn't support (text PBR with `meshy-n1`, `4k` with `meshy-6-lite`) also return `400`.

## Choose by project

| Project | `ai_model` | `texture_model` |
|---|---|---|
| Hero asset, product render, cinematic prop | `meshy-7.5` (`latest`) | `meshy-7` |
| Low-poly game asset / face-count budget | `meshy-smart-topology-latest` + `topology: "triangle"` | `meshy-n1` |
| Game character to rig and animate | `meshy-t2.5` (+ `target_polycount`) | `meshy-n1` |
| UGC where speed matters most | `meshy-t2` | `meshy-n1` |
| Stylized asset to edit/subdivide/rig in a 3D tool (quads) | `meshy-t3-preview` | `meshy-n1` |
| Quad mesh needing PBR or 4K/8K | `meshy-t3-preview` | `meshy-7` |
| Real object from 2–4 photos | `meshy-7.5` on Multi-Image to 3D | `meshy-7` |
| Detailed + low-poly version of it | `meshy-7.5` + `add_low_poly: true` | `meshy-7`, then Retexture the low-poly |
| Model to 3D print | `meshy-7.5`, `should_texture: false` (or `meshy-7` to print in color) | — |
| Cheap drafts | `meshy-6-lite` | `meshy-6-lite` |

## Geometry models

| | 7.1 | 6 (deprecated, dies 2027-01-28) | 6 Lite |
|---|---|---|---|
| Faces in the doc example | 890,226 | 678,776 | 30,513 |
| Mesh only, typical | 40 s | 80 s | 40 s |
| `geometry_resolution` 2k/4k | yes | no | no |
| Remeshed by default | no | no | yes, to 30,000 faces |
| Credits, mesh only | 20 | 20 | 5 |

`meshy-7.5` = `latest` = `meshy-standard-latest` (1,992,598 faces in the same example; GLB often 2–3× a 7.1 file). It adds `geometry_resolution: "4k"` on Multi-Image to 3D and `add_low_poly`. A `4k` mesh can reach ~10 M faces / 490 MB. Fixed names (`meshy-7.5`) repeat results; `latest`/`*-latest` move to newer models.

## Smart Topology models

| | T3 Preview | T2.5 | T2 |
|---|---|---|---|
| ID | `meshy-t3-preview` / `meshy-smart-topology-latest` | `meshy-t2.5` | `meshy-t2` |
| `target_polycount` | quads 100–15000 (default 7500); triangles 100–30000 (default 15000) | 100–30000 (default 15000) | 100–15000 (default 4000) |
| Faces, typical time | 8,155 (10 s) | 15,721 (15 s) | 4,353 (3 s) |
| Face type | quads by default, `topology: "triangle"` optional | triangles only | triangles only |
| Credits, mesh only | 10 | 5 | 5 |

`topology: "quad"` with T2/T2.5 → `400`. Remesh to quads keeps quads through Retexture, Convert, a `meshy-7`/`meshy-6-lite` refine, biped Rigging and Animation — in OBJ/FBX only. Remesh and UV Unwrap refuse a T3 Preview mesh.

## Texture models

| | `meshy-7` | `meshy-n1` | `meshy-6-lite` |
|---|---|---|---|
| Best for | realistic/PBR, close-ups | stylized, low-poly | drafts |
| Resolution | 2K/4K/8K | 2K base color only | 2K |
| PBR maps | yes | no | yes |
| Text prompt | yes | no (reference images only) | yes |
| Reference images | 1–4 | 1–4 | 1 |
| Quad mesh | yes | T3 Preview or a quad remesh in Retexture | yes |
| Typical 2K time | 35 s | 30 s | 30 s |
| Credits | 10 (15 at 8K) | 10 | 10 |

A textured task costs mesh + texture at that resolution. `meshy-n1` paints directly on the mesh (few seams, softer text/faces) and tops out at 7,999,999 faces.

## Low-poly companion (`add_low_poly`)

- `add_low_poly: true` with `meshy-7.5`/`latest`/`meshy-standard-latest` on Image to 3D, Multi-Image to 3D, or a Text to 3D one-call/preview task. **+10 credits.**
- Result in `output.low_poly` (own `id` and files): untextured, UVs + normal map, `low_poly_detail` `high|low` (default `low`), `low_poly_target_formats` `glb|fbx|usdz` (default `["glb"]`).
- A textured request with it needs `texture_model: "meshy-7"`; `meshy-n1`/`meshy-6-lite` return `400`. Refine refuses it.
- If it fails, the task still succeeds, `output.low_poly.status: "FAILED"`, and the 10 credits are refunded.
- Feed `output.low_poly.id` to Retexture to colour it; it is invisible to `tasks list`, has no webhook of its own, and dies with its parent task.

## Credit prices (per request)

Text to 3D / Image to 3D / Multi-Image to 3D with `texture_model: "meshy-7"`:

| | 7.5 / 7.1 / 6 | 6-lite | t2 | t2.5 | t3-preview |
|---|---|---|---|---|---|
| Mesh only | 20 | 5 | 5 | 5 | 10 |
| + 2K or 4K textures | 30 | 15 | 15 | 15 | 20 |
| + 8K textures | 35 | 20 | 20 | 20 | 25 |

Multi-Image to 3D supports no Smart Topology model. Ultra geometry (`geometry_resolution` 2k/4k) +5, 7.5/7.1 only. Any texture model other than `meshy-7` bills mesh-only + the Retexture price at that resolution.

| Task | Credits |
|---|---|
| Retexture 2K/4K · 8K | 10 · 15 |
| Remesh · UV unwrap | 5 each |
| Convert · Resize | 1 each |
| Model Edit | 20 |
| Rigging · Rigging Check | 5 · 1 |
| Animation | 3 per action |
| Text to Motion `prime` · `swift` | 10 · 3 |
| Video to Motion | 5 per second (rounded; 2.5 s = 13) |
| Text to Image / Image to Image | 3 (`nano-banana`, `-2-lite`) → 12 (`gpt-image-*`) |
| Analyze Printability | free |
| Repair Printability · Multi-Color Print · Auto Split | 10 each |
| Relief | 20 |

## Project totals (from the pricing page)

A rigged and animated game character: Image to 3D 15 + Rigging 5 + 3 animations ×3 = **29** (30 with Rigging Check). Low-poly game asset 20. Hero render 30 (35 at 8K). Detailed + low-poly pair 40 (50 textured). One-color print 20 (31 with a repair + convert). Color print 40 (50 with a repair).
