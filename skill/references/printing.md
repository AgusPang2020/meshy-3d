# 3D printing: analyze, repair, split, color, relief

Source: docs.meshy.ai/api/v2/{analyze-printability, repair-printability, auto-split, multi-color-print, relief}.

## Order of operations

1. Model untextured (`should_texture: false`), `geometry_resolution` `standard` or `2k`, add `stl`/`3mf` to `target_formats`.
2. `print/analyze` — free, no reason to skip.
3. `print/repair` — 10 credits, only if the verdict is bad. **Repair returns GLB only and strips textures**, so it is the model *after* colouring, not before.
4. `convert` (1 credit) to STL/3MF, or `print/multi-color` (10) for a colour 3MF, or `print/split` (10) for parts.

## Analyze Printability — `POST /openapi/v2/print/analyze` · free

| Param | Default | Notes |
|---|---|---|
| `input_task_id` \| `model_url` | | one of them |
| `printer_type` | `fdm` | `fdm` (1.0 mm walls), `sla` (0.8 mm), `full_color` (2.0 mm) |
| `intended_print_height_mm` | | 1–1000 mm; **xor** `intended_print_longest_side_mm`; needs a GLB for the height form |
| `intended_print_longest_side_mm` | | 1–1000 mm |

Result (`output.printability`):

- `status`: `healthy` \| `warning` \| `error` \| `unknown` (the worse of mesh checks and `thin_walls.status`), plus `issue_count`, `error_count`, `warning_count`, `evaluated_at`.
- `metrics`: `is_watertight`, `volume`, `non_manifold_edges`, `degenerate_faces`, `holes`.
- `intended_print`: `printer_type`, `height_mm` (null when sized by longest side), `longest_side_mm`, `wall_thickness_mm`, `dimensions_mm` `[w,d,h]` (null unless GLB).
- `thin_walls`: `thin_area_ratio` (0–1), `has_thin_walls`, `status` (`healthy` ≤0.05, `error` above).

Thresholds: holes 1–8 = warning, >8 = error; non-manifold edges 1–50 = warning, >50 = error; any degenerate face = warning; volume ≤0 = error; >5% thin surface = error. A cached result comes back instantly with no `Retry-After`.

## Repair Printability — `POST /openapi/v2/print/repair` · 10 credits

Same `printer_type` / `intended_*` inputs, plus `thumbnail_resolution`. Output: `model_urls` (**GLB only**), `thumbnail_url`, `print_repair_report`; v2 tasks also carry `intended_print`. Because it drops textures: analyse → repair → if colour is needed, Retexture → Multi-Color Print. CLI-only (no MCP tool).

## Multi-Color Print — `POST /openapi/v2/print/multi-color` · 10 credits

| Param | Default | Values |
|---|---|---|
| `input_task_id` \| `model_url` | | GLB/FBX; task GLB ≤8,000,000 faces (>limit → Remesh first) |
| `max_colors` | 4 | 1–16 |
| `style` | `realistic` | `realistic` (samples the texture, needs one base-colour texture with UVs on every part) \| `cartoon` (flat regions, also works with vertex colours) |
| `max_depth` | 4 | 3–6, `realistic` only; higher = finer colour, bigger file |
| `printer_brand` | `bambu` | `bambu`, `anycubic`, `creality`, `elegoo`, `flashforge`, `prusa`, `qidi`, `snapmaker`, `ankermake` — decides which slicer preset is embedded in the 3MF |

Output: `model_urls` with a `3mf` key. An untextured model returns `400` — texture it first.

## Auto Split — `POST /openapi/v2/print/split` · 10 credits

| Param | Default | Values |
|---|---|---|
| `mode` | `auto` | `auto` (Meshy chooses cuts) \| `by_parts` (names in `prompt`) \| `by_color` (source must be Image/Multi-Image to 3D; uses the first image) |
| `prompt` | | required for `by_parts`/`by_color`; up to 10 parts |
| `layout` | `assembled` | `assembled` \| `on_plate` (parts spread on a build plate; OBJ becomes Z-up, millimetres, ≤150 mm longest side) |
| `keep_texture` | `false` | |
| `connectors`, `connector_type` (`cube`\|`cylinder`), `connector_size` (0.1–0.8, default 0.5), `connector_height` (0.1–0.8, default 0.1) | | adds peg/hole joins |
| `target_formats` | `["glb"]` | incl. `3mf`, `blend` |

Output: `model_urls`, `thumbnail_url`, `texture_urls`, `part_count`; task may carry `prompt_ignored: true` when Meshy split by its own parts instead. Needs a model made with Meshy 6 or 7.

## Relief — `POST /openapi/v2/relief` · 20 credits

Bas-relief mesh + depth map from one photo — for printing, laser engraving or CNC.

| Param | Default | Values |
|---|---|---|
| `image_url` | required | public URL or data URI |
| `variant` | `low` | `high` (deeper carving, for prints) \| `low` (shallow: engraving, thin plaques) |
| `carving_mode` | `emboss` | `emboss` (nearer parts raised) \| `engrave` (inverted) |
| `size_mm` | 60 | longer side |
| `carving_depth_mm` | 6 high / 3 low | |
| `should_generate_model` | `true` | `false` = depth map only |
| `remove_base`, `removal_threshold` (0.01), `base_thickness_mm` (1) | | |
| `bend_mode` | `off` | `off` \| `convex` \| `concave`, with `bend_axis` `xz`\|`yz` and `bend_angle` 60 |
| `mesh_resolution` (1024), `target_formats` (`["glb"]`), `color_mapping` (false) | | |

Output: `model_urls`, `texture_urls`, `depth_map_url`, `thumbnail_url`. A relief model can't be retextured (`403`), so colour it in the same request with `color_mapping`.

## Practical rules

- `4k` geometry fails printability checks more often and overwhelms slicers — stay at `standard`/`2k`.
- Thin walls are judged against the printer: FDM 1.0 mm, SLA 0.8 mm, full-colour 2.0 mm.
- Any repair invalidates the STL/3MF you already had; re-`convert` the repaired task.
