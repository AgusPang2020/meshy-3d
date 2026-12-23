# Text to Image and Image to Image

Source: docs.meshy.ai/api/v2/{text-to-image, image-to-image}, /api/pricing.

Use these when the user wants **images** — concept art, a turnaround sheet to feed Multi-Image to 3D, or a restyle. They never produce geometry; a photo → model job is Image to 3D.

## Text to Image — `POST /openapi/v2/text-to-image`

| Param | Default | Notes |
|---|---|---|
| `ai_model` | required | `nano-banana`, `nano-banana-2`, `nano-banana-2-lite`, `nano-banana-2-1`, `nano-banana-3`, `nano-banana-pro` (Pro plan+), `gpt-image-2`, `gpt-image-2-5-flare`, `gpt-image-2-5-sunburst`, `gpt-image-2-6-flare`, `gpt-image-2-6-sunburst` |
| `prompt` | required | |
| `aspect_ratio` | `1:1` | `1:1`, `16:9`, `9:16`, `4:3`, `3:4`; `3:2` and `2:3` only on GPT Image models |
| `background` | `transparent` | `transparent` (PNG with the background removed) \| `opaque` |
| `generate_multi_view` | `false` | renders extra views (front/right/back/left) → one task, several usable images |
| `pose_mode` | — | `a-pose` \| `t-pose` for character sheets |

Output: `image_urls` (array).

## Image to Image — `POST /openapi/v2/image-to-image`

`reference_image_urls` (1–4) **or** `input_task_id` (a SUCCEEDED Text to Image / Image to Image task; if both, the task wins and **every** image it made is used — up to three for a multi-view task).

Plus the same `ai_model` (required), `prompt` (required), `aspect_ratio`, `background`, `generate_multi_view`. Output: `image_urls`.

## Credits

| Model | Text to Image | Image to Image |
|---|---|---|
| `nano-banana`, `nano-banana-2-lite` | 3 | 3 |
| `nano-banana-2-1`, `nano-banana-3` | 4 | 4 |
| `nano-banana-2` | 6 | 6 |
| `nano-banana-pro` | 9 | 9 |
| GPT Image models | 9 | 12 |

## Feeding 3D

- One image → `Image to 3D` with `input_task_id` (the task must have produced **exactly one** image).
- Several views → `Multi-Image to 3D` with the same `input_task_id` (it accepts one to four images, front first).
- `generate_multi_view: true` on a character sheet plus `Image to Image` restyling is the cheap way to get consistent turnarounds before a paid 3D task.

```bash
meshy text-to-image create --ai-model nano-banana-3 --prompt "character turnaround sheet, neutral grey background" \
  --generate-multi-view --wait -o out/sheet/
```
