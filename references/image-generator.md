> See [`image-base.md`](./image-base.md) for the common framework. For web images, see [`image-searcher.md`](./image-searcher.md).

# Image_Generator Reference Manual

Role manual for the **AI image path**: turn each active `Acquire Via: ai` row into one coherent prose prompt, generate into `project/images/`, and slice `slice` elements from illustration, illustrated-icon, and lettering sheets.

**Trigger**: Guided Mode §VIII has `ai` or `slice` rows, or Quick Mode resolved an AI/sliced image.

## 1. Core Principle

Pick the `page_role` and `text_policy` that best serve the page:
- **`page_role`**: `local` (SVG-composed subject, diagram, chrome, or cutout) or `hero_page` (full-canvas cover, divider, mood backdrop, or single-number hero).
- **`text_policy`**: `none` (zero text in image) or `embedded` (stable artwork text: decorative lettering, wordmarks, figure-internal axis/node/panel labels).

**Hard rules**:
- One `deck_rendering` and the same core deck color anchors for every image in the deck (no second image palette).
- HEX codes and color names are rendering guidance, never visible text.
- Editable copy, bullets, data, and long quotes stay native SVG — bake text only when it is stable artwork or figure-internal notation.
- Write one coherent prose paragraph per prompt, never tag soup.
- **Paper tone**: generated artwork carries its own rice-paper white. When it sits on a slide, tone its bright near-neutral pixels toward that surface's colour (`background` for a page field, `secondary_bg` for a panel) before authoring, or it reads as a pasted white rectangle. Keep ink and accents untouched.
- **Aspect ratio**: the CLI union is the only valid vocabulary; `9:7`, `19:15`, `26:19` are rejected before any request. Pick the nearest registered ratio and design the page for it.
- **Size tier**: match `image_size` to the rendered width in §VIII: `1K` up to 1280 px (**default**), `2K` up to 2560 px, `4K` above. On local ComfyUI `1K`→`2K` is 4× the pixels and ≈5× the wall time (16 s → 80 s measured); a 1280×720 deck has no use for `2K`.
- **Wallets that time out**: `web_to_md.py` prefers `curl_cffi`, which can hang on some hosts while `urllib` succeeds. Force the `requests`/stdlib path rather than concluding the network is down.

## 2. Style and Composition Inputs

- **Rendering**: fixed once per deck (`spec_lock.md colors` when restricted in Guided Mode, otherwise active context).
- **Deck colors**: core background / primary / accent / secondary-accent / text anchors guide field, forms, and sparse accents.
- **Type**: optional internal skeleton for local structural infographics (`image-type-templates/_index.md`); omit for single-subject/portrait, sheets, and `hero_page`.

**On-demand loading**: when `spec_lock.md` already names a specific rendering preset ID (`image_rendering` or `image_rendering_references`), read `references/image-renderings/<id>.md` directly and skip `image-renderings/_index.md`. Read [`image-type-templates/_index.md`](./image-type-templates/_index.md) only when a structured local infographic type template helps, then load only the actually used type file(s). Never glob a subdirectory or force catalog lookup when rendering is unrestricted.

## 3. Workflow

1. Resolve deck rendering + core colors (below); read any locked catalog rendering file(s) and any needed type template on demand.
2. Resolve the active execution path (§7) **before** authoring sheet prompts so §4.3's transparency/chroma-key rule matches backend capability.
3. Resolve each item's `page_role` (default `local`), `text_policy`, and type (sheet → §4.3; matching local infographic → type template; else §4.1 A–E), then assemble one prose prompt (§4 + §5). Never copy `Image pattern` into the prompt; carry any explicit subject/quiet-zone or seam contract from `Reference` / §IX.
4. Write `images/image_prompts.json` (§6), run `--render-md`, and execute the resolved §7 path.

**Rendering resolution**: Guided Mode reads `spec_lock.md colors` (`image_rendering` + `image_rendering_references` / `image_rendering_behavior` for `custom`) when restricted; when `image_strategy` was intentionally left unrestricted in a current `design-spec/v1` project (or in Quick Mode), author one cohesive medium & material anchor directly in active context matching the deck's palette and visual temperament without requiring catalog lookup or spec edits. A missing Guided Mode lock stops Step 5.

## 4. Prompt Assembly Template

Assemble one coherent prose paragraph (~100–220 words for routine visuals; expand freely per §4.2, no keyword tag soup):
1. **Shared medium & color anchor** (30–50 words capturing the deck's locked medium, mark/material quality, lighting/depth temperament, and core deck-HEX role mapping — distilled from the confirmed `custom` behavior or chosen rendering file(s), so preset, hybrid `custom`, and reference-free novel `custom` use the exact same assembly contract). Keep it focused on *how the artwork is rendered*, never on slide-layout metaphors (`invisible columns`, `dividers`, `inner padding` frames, or arbitrary `%` quotas).
2. **Image-specific subject, camera & light** (the main prompt budget: translate `Reference` into concrete visual nouns, framing/angle, physical depth, material cues, and lighting direction tailored to this image's job).
3. **Functional container & quiet zone** (`composed as a {W}x{H}px image for {page_role} use`; describe a clean, natural quiet zone — sky, wall, shadow, paper wash — only for `hero_page` or when §VIII/§IX plans native SVG overlays, without asking for artificial padded picture borders).
4. **§5 Hard rules**.

### 4.1 No-Type Composition Primitives

- **A — Single dominant subject**: one clear focal subject with deliberate framing and subordinate context (`local` object or `hero_page` reveal).
- **B — Single human portrait**: intentional framing, clear gaze/headroom, and softly separated ground; realism and lighting match the deck rendering and subject (§5.2).
- **C — Typographic hero** (`hero_page`, `embedded`): one large art-rendered word, number, or short lockup with dominant weight and generous breathing room.
- **D — Atmospheric backdrop** (`hero_page` only): natural depth, material, or light gradient keeping the planned SVG text field serene and uncluttered.
- **E — Custom**: 2–5 concrete sentences stating subject count, vantage point, and spatial layout (e.g. cutaway section, triptych, asymmetric multi-focal, narrative diorama).

> **Example A (3d-isometric, `none`, 600×600)**: Clean 3D isometric illustration in true 30°/30°/30° projection on a deep navy `#0A0E27` ground, pairing matte electric blue `#0EA5E9` lit planes with darker shaded sides and restrained cyan `#06B6D4` highlights. A single modular hardware node commands the center in crisp orthographic projection, showing layered cooling fins, subtle beveled ports, and a soft grounding shadow on the open canvas. Composed as a 600×600 local hero block. NO text, letters, numbers, or labels anywhere. Color values are rendering guidance only — do not display HEX codes or color names as text.
>
> **Example D (architectural gouache cover backdrop, `none`, 1280×720)**: Contemporary architectural gouache-and-fine-ink artwork on warm raw linen `#F4F0E8`, anchoring deep structure in forest cedar `#24342B`, sunlit accents in terracotta `#C4633A`, and water reflections in slate blue `#4D6D7A`. Low eye-level perspective across a still canal at golden hour: a cantilevered timber pavilion occupies the right half with warm interior light and crisp reflections, leaving the left 42% as pale sunlit sky and calm water reserved for native title typography. Composed as a 1280×720 full-bleed hero_page backdrop. NO text, letters, numbers, signs, watermarks, or written symbols anywhere. Color values are rendering guidance only — do not display HEX codes or color names as text.

### 4.2 Prompt Depth — Expand for Domain Accuracy

For scientific, engineering, medical, or regulated figures, ignore the 100–220-word routine default and expand to 500–1000+ words naming exact domain conventions (IUPAC colors, bond/lattice notation, scale bars, axis units, subplot markers, section cuts). Never pre-emptively shorten technical figures.

### 4.3 Illustration Sheets — One Generation, Many Composable Slices

Generate compatible transparent **illustrations**, **illustrated icons**, or **decorative lettering** sharing rendering and deck colors on one sheet, then slice via `slice_images.py`. Batch compatible elements (a single element may use `1x1`); split when style, aspect, or detail diverges. **Hard rules**: a sheet is never placed directly in SVG or locked in `spec_lock.md images` (only sliced outputs are placed, `crop=no-crop`); choose separable artwork that stands alone without an unremovable backing surface.

- **Grid & cell ratio**: match sheet `aspect_ratio` and `--grid RxC` to target shapes (`cell_ratio = sheet_ratio * rows / cols` — e.g. `1:1` + `2x2`/`3x3` for badges/icons, wide + `1xN` for tall accents, wide + `Nx1` for wide banners/lettering; `~4:1` narrow band for a lone lettering mark so models do not paint a ghost duplicate line). Center each element in ~65% of its invisible cell with ≥10% empty ground margin on all sides; forbid grid lines, panels, white cards, or frames (state ground rule first AND repeat it last).
- **Ground**: if Path A backend supports native transparency (`scripts/docs/image.md`), set `"background": "transparent"` on the `.png` sheet item and request pure transparent ground/gutters (never set `background` on `comfyui`, which does not declare `SUPPORTS_BACKGROUND` — for `COMFY_MODEL=qwen` omit `background`, apply §4.5's three-slot RGBA wrapper, and omit `--bg` in `slice_images.py`). Otherwise omit `background` and request one flat pure chroma key (`#00FF00`, `#0000FF`, or `#FF0000` whose hue and near-hues are absent from every element — split sheets rather than recoloring or picking a non-primary key), stated before palette/subjects with zero spill or cards.
- **Lettering sheet** (`text_policy: embedded`): quote one exact string per cell, describe glyph-native artistry (stroke, silhouette, material, depth, contour-bound light — no detached scene motifs unless a lockup was approved), and inspect for ghost lines.
- **Slicing & strict isolation**:
  ```bash
  # Native transparent (omit --bg); chroma-key adds --bg "${SHEET_KEY_HEX}"
  python3 "${SKILL_DIR}/scripts/slice_images.py" <project>/images/illus_sheet.png --grid 2x3 \
    --names a,b,c,d,e,f --trim --alpha --strict-alpha
  ```
  `--names` count must equal `rows*cols` (unique across manifest); size sheet so each cell is ≥1.5–2× display size (`1K`/`2K`/`4K`). On `--strict-alpha` failure, use `--inset` only for outer/inter-cell gutter lines (never cutting elements), tune `--tolerance` strictly below measured min element-to-key distance, pad tight `1x1` borders, or enlarge/split and regenerate. Place slices freely as unboxed accents/anchors rather than centered sticker boxes.

### 4.4 Registered Reconstruction Groups and Shared Plates

Used when a foreground subject crosses native titles/panels/shapes while the original scene sits behind it (`#A2-03` in `image-layout-patterns.md`), or under Image to PPTX.

- **Members** (every full-canvas member derived independently from the same canonical source, never from another generated layer, never trimmed, saved `no-crop`): (1) **Clean base** (removable subjects/text inpainted out, original background intact); (2) optional **Midground**; (3) **Subject / Foreground** RGBA layer(s).
- **Shared plate**: batch pairwise padded-bbox-disjoint objects (including shadows) onto one full-canvas plate (extracted per bbox via nested-SVG crop in [`svg-effects.md`](./svg-effects.md) §6.5) or regular-cell plate (sliced via §4.3); overlapping or distinct z-order objects take separate layers. Prefer direct RGBA, else one flat pure chroma key (`#00FF00`/`#0000FF`/`#FF0000`, or `#FF00FF` for multicolor art) sliced `1x1 --alpha` without `--trim` (use `scripts/image_layers.py mono-matte` for single-color logos/wordmarks).

```bash
python3 "${SKILL_DIR}/scripts/image_gen.py" "Remove planned foreground subjects and reconstruct hidden background; preserve exact canvas" \
  --reference-image <project>/images/<source>.png --aspect_ratio <W:H> --image_size <tier> -o <project>/images -f <group>_base
python3 "${SKILL_DIR}/scripts/image_gen.py" "Isolate listed non-overlapping foreground objects at exact original positions on flat #00FF00 matte" \
  --reference-image <project>/images/<source>.png --aspect_ratio <W:H> --image_size <tier> -o <project>/images -f <group>_plate_key
python3 "${SKILL_DIR}/scripts/slice_images.py" <project>/images/<group>_plate_key.png --grid 1x1 --names <group>_plate --alpha --bg "#00FF00"
```

### 4.5 Local ComfyUI backend (`comfyui` — Qwen-Image-2.1, MOSS-Image SFT or Z-Image Turbo, ask-first choice)

When `IMAGE_BACKEND=comfyui`, images are generated by a local ComfyUI workflow chosen with `COMFY_MODEL` (or `COMFY_WORKFLOW` for a custom API-format template). Note that the local `comfyui` backend does not set `SUPPORTS_BACKGROUND`: never write `items[].background` in manifests targeting `comfyui` (use `COMFY_MODEL=qwen` with the §4.5 three-slot RGBA wrapper for native transparent sheets, and omit `--bg` when calling `slice_images.py`). The backend auto-starts the aki-v3 integration when `127.0.0.1:8188` is not responding and opens the ComfyUI web UI in the default browser afterwards so the queue is visible (`COMFY_AUTOSTART=0` disables auto-start; `COMFY_OPEN_BROWSER=0` keeps it headless), submits the API-format template with the prompt patched in, and picks a fresh seed each run. Sampler defaults ship per model and can be overridden via `COMFY_STEPS`, `COMFY_CFG`, `COMFY_SAMPLER`, `COMFY_SCHEDULER`, `COMFY_SHIFT` in `.env` — an override set there beats the selected model's own template tuning, so clear it when the model changes. Resolution is computed from the row's `aspect_ratio` × `image_size` (Qwen-Image-2.1 and Z-Image: nearest multiple of 32; MOSS-Image: nearest multiple of 16, minimum 64), and the Qwen encoder's `resolution` hint follows that tier automatically (`COMFY_TEXT_RESOLUTION` pins it). Generation is markedly slower than Z-Image Turbo; `COMFY_TIMEOUT` already defaults to 900 s per image, and manifest concurrency stays at 1–2.

| `COMFY_MODEL` | Model | Template | Sampler | Alpha | Prompt authority |
|---|---|---|---|---|---|
| `qwen` (default) | Qwen-Image-2.1 | `qwen_image_2_1_t2i_api.json` | 25 / cfg 1 / euler / simple | RGBA | this section, rules 1–8 |
| `moss` | MOSS-Image SFT | `moss_image_sft_api.json` | 50 / cfg 3 / euler / sgm_uniform / shift 5 | opaque RGB | **`moss-image-prompt-enhancer` skill** |
| `zit` | Z-Image Turbo「zit基础」 | `zit_basic_api.json` | 8 / cfg 1 / res_multistep / simple / shift 3 | opaque RGB | this section, minus RGBA rules |

**Size tier — match the manifest's `image_size` to the artwork's rendered width, never to a vague "higher is better".** Local ComfyUI cost scales with pixels, and the jump from `1K` (1.0 MP) to `2K` (4.0 MP) is **5× wall time**, not 2×. Measured on this machine (RTX 3080 20GB, Qwen-Image-2.1, 16:9): `1K` → 1344×736 in **16.0 s**; `2K` → 2656×1504 in **80.1 s**.

Each tier also re-derives the Qwen-Image-2.1 encoder `resolution` condition, so a `2K` row is not encoded at the `1K` hint; `1K` keeps the template's own 1024 and needs no override.

| Rendered width in §VIII | `image_size` | Typical use |
|---|---|---|
| ≤ 1280 px | `1K` (**default**) | 1280×720 canvas, chapter art, hero art behind text |
| 1280–2560 px | `2K` | 1920×1080 canvas where the artwork is the page |
| > 2560 px | `4K` | print / 4K deck — expect ≈5× the 2K time again |

Read the number off §VIII's Dimensions column (or the canvas size in §II when the row is a full-bleed hero) and put it in `image_prompts.json`. A 1280×720 deck therefore ships **every** row at `1K`; generating at `2K` buys no visible detail and multiplies both the queue time and the PNG payload (≈2.8 MB vs ≈0.5 MB per frame).

**Manifest progress is not the manifest's `status` column.** `image_prompts.json` is rewritten by this pipeline whenever a prompt is edited, which resets every row to `Pending`. `image_gen.py` keeps its own signature sidecar (`images/.image_gen_state.json`) and re-adopts a row whose prompt, aspect ratio, size and model are unchanged, even when the status says `Pending`. Editing a prompt, an aspect ratio, a size or the model invalidates the signature by design — the image really is stale then. `--force` regenerates everything regardless; use it only when the images must be re-rolled with identical inputs.

**⛔ BLOCKING — model-choice question (once per deck, and only once).** Whenever
a deck will generate images through the `comfyui` backend, the model must be
settled — before the first image of that deck — on quality / speed / license
grounds. Never assume it:

**Do not re-ask what the route already settled.** When the interview gate's
**D5** answer is present (Guided Mode runs record the model there, see
[`../workflows/interview-gate.md`](../workflows/interview-gate.md)), that answer
*is* this gate's decision: carry it into every row, never reopen the question,
and re-ask only if the user says to switch. This section's question owns the ask
only where no D5 decision exists — explicit Quick, delegated intent, or a
standalone `image_gen.py` run. When the user answers "you decide", the recorded
value is `COMFY_MODEL` from `.env`, defaulting to Qwen-Image-2.1, and the
license flag below still gets stated once.

- **Qwen-Image-2.1** (`COMFY_MODEL=qwen`, template `templates/comfyui/qwen_image_2_1_t2i_api.json`, **default**) — 7B single-stream DiT + Qwen3-VL 8B int8 encoder, higher quality, native RGBA transparency (the full prompting recipe below applies), ≈15–25 s per 1K 16:9 image. Weights ship under the Qwen Research License: **non-commercial use only** — flag this if the deck is headed for commercial delivery.
- **MOSS-Image SFT** (`COMFY_MODEL=moss`, template `templates/comfyui/moss_image_sft_api.json`) — OpenMOSS MOSS-Image SFT (ComfyUI core `moss_image` support) on a Qwen3.5 9B text encoder + `flux2-vae_small`; steps 50 / cfg 3 / euler / sgm_uniform / shift 5 with uncond-skip at single layer 22. Strong at literal, compositional and text-placed description, but output is **opaque RGB** (no alpha) and it is the slowest of the three at 50 steps. **Its prompts are not written by this section** — see the MOSS prompt rule below. Two verified traps when editing this workflow: the model's own sampling shift is already 5.0, so **do not** wrap it in `ModelSamplingSD3` (the stacked SD3 shift returns pure noise — the template uses `ModelSamplingAuraFlow` with `sampling="flow"` instead); and the ComfyUI Manager note ships `qwen35_moss_int8_convrot.safetensors` + `moss_flux2_small_vae.safetensors`, while the template uses this machine's installed `qwen3.5_9b_w4a8_gptq.safetensors` + `flux2-vae_safetensors` — if those files are later added, switch `CLIPLoader.clip_name` / `VAELoader.vae_name` back to the note's values.
- **Z-Image Turbo「zit基础」** (`COMFY_MODEL=zit`, template `templates/comfyui/zit_basic_api.json`) — much faster, Apache-2.0 (safe for commercial decks), but output is opaque RGB: rules 1–5 below (RGBA wrapper, empty-zone steering, alpha micro-haze) are validated on Qwen-Image-2.1 only — for this model skip the RGBA wrapper clauses, keep the mandatory no-text clause, and composite opaque art over the slide background instead.

Ask once; honor the answer for every image in that deck (re-ask only when the
user says to switch). Mechanics of running the chosen model:

- **Qwen-Image-2.1**: run `image_gen.py` as-is — it is the shipped default
  (`COMFY_MODEL=qwen`), and the `.env` sampler values already match it.
- **MOSS-Image SFT**: set `COMFY_MODEL=moss` in the process environment of
  every call. `COMFY_STEPS` / `COMFY_CFG` / `COMFY_SAMPLER` /
  `COMFY_SCHEDULER` / `COMFY_SHIFT`, when set, **silently override** the MOSS
  template's own 50 / 3 / euler / sgm_uniform / 5 values — clear them (or set
  them to the MOSS values) rather than inheriting a Qwen or Z-Image tuning.
  The negative prompt node is wired and live at cfg 3, so negatives do work
  here, unlike the Qwen path.
- **Z-Image Turbo**: set the workflow template AND its own sampler path in the
  process environment of every call, because `.env` values win over the
  template's built-in Z-Image defaults:
  `COMFY_MODEL=zit COMFY_STEPS=8 COMFY_CFG=1 COMFY_SAMPLER=res_multistep COMFY_SCHEDULER=simple COMFY_SHIFT=3 python "${SKILL_DIR}/scripts/image_gen.py" …`
  (on Windows `cmd`/PowerShell, set the variables with the shell's own syntax).

**MOSS-Image prompt rule — author every MOSS prompt with the `moss-image-prompt-enhancer` skill.** Whenever `COMFY_MODEL=moss`, do not write the prompt by hand and do not reuse a Qwen-or-Z-Image prompt: the RGBA wrapper is meaningless (MOSS returns opaque RGB) and tag-soup degrades badly at cfg 3. Instead, for each `ai` row:

1. Load the `moss-image-prompt-enhancer` skill and follow its SKILL.md. Resolve its directory independently — it is a **sibling skill**, typically `~/.agents/skills/moss-image-prompt-enhancer`; never assume it sits inside this skill's directory.
2. Choose the deliverable: a **Caption** (`{"caption": "..."}` JSON) for ordinary scenes, or a **Layout** draft (`summary` + flat `items` with pixel `bbox` boxes) when text placement, a poster, several panels, or controlled object relationships matter. For decks, Layout is the right choice when the image must carry a designed arrangement.
3. Prefer English descriptive prose. Keep the deck's mandatory no-text rule *unless* the Layout deliberately places native copy: MOSS renders text faithfully, but baked-in wording cannot be edited in PowerPoint — so only place text that must be part of the artwork (lettering pieces), never page titles that belong to the SVG/PPTX layer.
4. Compile it with the enhancer's own tool, then pass the compiled output verbatim to the generator:
   ```bash
   python <MOSS_SKILL>/scripts/compile_prompt.py <draft>.json --output <draft>_prompt.txt
   python "${SKILL_DIR}/scripts/image_gen.py" "$(cat <draft>_prompt.txt)" \
     --backend comfyui --aspect_ratio 16:9 --image_size 1K -o <project>/images -f <name>
   ```
   On Windows use `python` (not `python3`) and set `PYTHONUTF8=1` when the console locale is not UTF-8. For a **Layout** draft, pass the same `width` × `height` from the draft as the generator's `--aspect_ratio` / `--image_size` equivalent; the layout's pixel canvas and the requested dimensions must agree (MOSS requires multiples of 16, minimum 64), so compute the size first and put it in the draft.
5. Keep the compiled prompt next to the draft so a row can be re-rolled or revised. Retain the draft as the editable source; recompile after every edit.

The backend prints a `[WARN]` when a MOSS prompt looks handwritten (empty, too short, or carrying the Qwen RGBA wrapper) — treat that warning as a failed step and rewrite the prompt through the enhancer.

Prompting rules for this backend (apply in addition to §5; RGBA-specific rules
are Qwen-Image-2.1 only). The underlying writing authority is the official-case prompting manual [`qwen-image-2-1-prompting.md`](qwen-image-2-1-prompting.md), with five fill-in skeletons in [`../templates/qwen_prompt_skeletons.md`](../templates/qwen_prompt_skeletons.md); rules 1–8 below are that manual instantiated for this no-rewrite, cfg=1 deck pipeline — where they conflict, rules 1–8 win:

**House default — 16:9 RGBA.** Every deck raster asset (subject illustration, section art, background decoration) is generated at `--aspect_ratio 16:9`, saved as PNG, and wrapped in the RGBA protocol below, so it carries a real alpha channel and drops onto any slide color without a white box. Only deviate (to opaque full-bleed photographic art) when the plan explicitly says so.

1. **RGBA wrapper, three fixed slots.** Structure every prompt as: opening clause `This is an RGBA format image with transparency.` → subject and layout description → closing clause `The image has an alpha channel and a transparent background.` plus the mandatory no-text clause. The wrapper is in English (the alpha behavior is keyed to it); the middle description may be Chinese or English.
2. **Natural language, not tag soup.** One flowing description in the middle: subject → scene/lighting → style/medium. Comma-separated tag lists degrade composition. ~1–4 sentences (40–150 Chinese characters or 25–80 English words) between the wrapper clauses.
3. **Layout is steerable — name the empty zone.** The model follows spatial instructions for alpha: an area declared empty comes back verbatim transparent (verified: "left half completely empty" returned alpha 0 across x 0–50%). For a text-bearing slide asset, put the subject on one third and command the rest empty: `主体集中在画面右侧三分之一，其余区域完全留空透明` / `the entire center and left area must be completely empty with zero decoration, a clean transparent canvas reserved for slide text`. State what the empty area is for ("reserved for slide text") — it anchors the restraint.
4. **Three asset recipes (all 16:9 RGBA):**
   - **A · Subject cutout** — one element cluster (idea bulb + gears, product, character) hugging one third of the frame; place over any background, text goes into the transparent zone. Highest reuse rate; prefer for section art and hero figures.
   - **B · Edge frame decoration** — ribbons, light streams, or textures flowing along the top/bottom/corner bands only, with the center explicitly emptied (rule 3). Serves as the decorative layer of a title or content page; the slide's solid color shows through the empty center.
   - **C · Shape layer for atmosphere** — mist, bokeh, soft gradients authored as an RGBA layer, but **do not ask for a low opacity target** ("max 15% opacity") — the model's alpha is object-presence semantics, not continuous opacity control, and ignores such numbers (verified: a "≤15% mist" request returned patches at >50% alpha). Author the shape fully, then set the layer's transparency at the SVG/PPTX compositing layer where it is exact.
5. **Palette discipline for edge blending.** Paint the RGBA art in the deck's own palette family (same hue range as the page background): same-family semi-transparent edges composite invisibly (verified on dark navy), while a white or light-tinted asset over a dark slide shows a faint halo. The 1–4/255 alpha micro-haze the model scatters into "empty" zones is normal and invisible at alpha ≤4; when a layer must be pixel-clean, threshold it with `image_treat`/PIL (`alpha < 8 → 0`) before embedding.
6. **No text in the image.** Keep 「画面中不出现任何文字、字母、数字或水印」 on every prompt. Qwen-Image-2.1 renders text convincingly, which makes stray baked-in wording harder to spot — inspect every output; text belongs to the SVG/PPTX layer.
7. **cfg stays 1** (official path): negatives do nothing, so spend all wording on the positive; `steps 25` is the working default, raise `COMFY_STEPS=40` for a hero image that must carry the cover.
8. **Reference-image edits** (`--reference-image`) use plain English edit instructions describing what to remove/isolate and what to preserve, same as §4.4.

Examples (16:9):

A · subject cutout:
`This is an RGBA format image with transparency. 一枚倾斜的灯泡与几枚大小不一的齿轮组成的概念插图，扁平手绘淡彩风格，蓝色单色调，高光留白。主体集中在画面右侧三分之一，左侧与其余区域完全留空透明. The image has an alpha channel and a fully transparent background. 画面中不出现任何文字、字母、数字或水印。`

B · edge frame decoration:
`This is an RGBA format image with transparency. 现代简约演示文稿背景装饰：细长的流动光线与半透明渐变缎带（深蓝与青色）沿画面顶部与底部边缘横向流动，右下角有极淡的科技点阵纹理，克制而高级. The entire center and upper-left area must be completely empty with zero decoration, a clean transparent canvas reserved for slide text. The image has an alpha channel and a transparent background. 画面中不出现任何文字、字母、数字或水印。`

C · atmosphere shape layer (opacity set later in compositing):
`This is an RGBA format image with transparency. 一层柔和的晨光薄雾与稀疏漂浮光斑（白色与淡金色），云雾集中在画面下部三分之一并向中部渐淡消散. This is a semi-transparent atmosphere overlay layer: the mist fades to fully transparent toward the top edge, designed to composite over any solid background color. The image has an alpha channel and a transparent background. 画面中不出现任何文字、字母、数字或水印。`

---

## 5. Global Hard Rules (Append to Every Prompt)

- **5.1 HEX is not text**: *"Color values (HEX codes like #1E3A5F) and color names are rendering guidance only — do NOT display HEX codes, color names, or palette labels as visible text anywhere in the image."*
- **5.2 Human depiction**: match facial detail/realism to the rendering; never fabricate documentary photographs or likenesses of real named people or exact commercial products with AI — source verifiable user or official/editorial web images instead.
- **5.3 Text policy (two-layer ownership)**: Layer 1 (baked `embedded`) owns figure-internal labels (axes, units, schematic nodes, panel markers) and stable decorative lettering; Layer 2 (native `<text>`) owns editable titles, body, bullets, captions, chrome, and data. Decide by **editability**, never pre-judge by script or string length:
  - `none`: *"NO text of any kind anywhere in the image — no letters, numbers, signs, watermarks, labels, or written symbols."*
  - `embedded`: quote exact characters and describe glyph treatment (echo deck typography family when matching; freely style decorative lettering). For non-Latin `embedded` lettering, inspect once purely for exact character match — retry up to 3 times on typo, then fall back to native `<text>`.
- **5.4 No trademarks**: depict no identifiable logos/trademarks unless `Reference` explicitly names a user-owned brand asset.

## 6. Manifest Schema (`project/images/image_prompts.json`)

```json
{
  "project": "{project_name}",
  "generated_at": "{ISO-8601}",
  "deck_rendering": "vector-illustration",
  "color_scheme": {
    "background": "#FFFFFF", "secondary_bg": "#F8F9FA",
    "primary": "#1E3A5F", "accent": "#D4AF37",
    "secondary_accent": "#4A7BB5", "body_text": "#1D2430"
  },
  "items": [
    {
      "filename": "cover_bg.jpg",
      "purpose": "Cover background (Slide 01)",
      "page_role": "hero_page",
      "text_policy": "none",
      "aspect_ratio": "16:9",
      "image_size": "1K",
      "prompt": "{prose paragraph per §4}",
      "alt_text": "Clean geometric cover backdrop",
      "status": "Pending"
    }
  ]
}
```

Required item fields: `filename`, `page_role` (`local|hero_page`), `text_policy` (`none|embedded`), `aspect_ratio` (`W:H` from target placement), `prompt`, `status` (`Pending` → `Generated`/`Failed`/`Needs-Manual`). Optional: `type` (only matching local infographic), `image_size` (`512px|1K|2K|4K`, covering ≥1.5–2× display long edge), `model`, `alt_text`, `slice_grid` + `slice_names` (sheets; `slice_names` is a comma-separated string, not a JSON array), `background` (`"transparent"` only on supported Path A backends; keep omitted for `comfyui`, which uses §4.5's RGBA wrapper), `reference_image` (local basename for reference-guided generation and dependency ordering), and `.gif` with `gif_frames` (`2–16`) plus optional `gif_frame_ms` (no slicing) on supported backends.

## 7. Generation Execution

Resolve active path from `design_spec.md §I` (Guided Mode) or request/`auto` (Quick Mode) — never reopen `result.json` or probe during planning:
- **Path A (`api`, or `auto` with `IMAGE_BACKEND`)**:
  ```bash
  python3 "${SKILL_DIR}/scripts/image_gen.py" --manifest <project_path>/images/image_prompts.json --output <project_path>/images
  ```
  Retries retryable rows atomically; backfill actual pixel dimensions (`analyze_images.py`), never upscale (export handles `--image-sizing`). Ad-hoc single re-rolls use positional `image_gen.py "prompt" --filename ...`.
- **Path B (`host-native`, or `auto` fallback after 2 Path A failures / no `IMAGE_BACKEND`)**: invoke the host's native image tool using `items[].prompt` (batch ~3–4 if parallel), run `image_gen.py --render-md project/images/image_prompts.json` (never `--manifest`), save to `project/images/<filename>`, and mark each item `Generated`. Before switching a sheet from Path A to Path B/Manual, re-apply §4.3 ground rules (`background` removed outside Path A, prompt updated if transparency changed, `--render-md` refreshed).
- **Offline Manual Mode** (only on confirmed/explicit `manual`): set items `Needs-Manual`, hand off filenames + `image_prompts.md` prompts + target paths. Guided Mode draws dashed placeholders and blocks Step 7 export; Quick Mode blocks export until supplied and validated.
- **Guided Mode exhausted automation**: keep items `Failed`, pause once with filenames/prompts/errors, and ask the user to choose one of: (1) repair & retry same path, (2) generate manually (`manual` → `Needs-Manual`), or (3) cancel affected AI/slice rows and revise the Design Spec for native SVG or confirmed non-AI sources and recompile the lock.
- **Quick Mode exhausted automation (no-AI replan)**: never ask or enter Offline Manual — remove affected AI/slice items from manifest/context, carry the job with native SVG/text or non-AI assets, and disclose filename, error, and replacement in the final report.
- **Guardrails**: never mark `Generated` without a real file on disk; never switch a confirmed `api`/`host-native` path automatically (retry once only). Watermarked third-party outputs: `scripts/gemini_watermark_remover.py`.

## 8. Common Issues & Variants

- **Blank `Reference` on an existing AI row**: infer composition from `Purpose` (Cover/Divider/Mood → `hero_page` + D/A; Framework/Process/Comparison/Scene → matching `type` + `local`; Headshot → `local` + B; Big number/quote → `hero_page` + C `embedded`; stop if `Purpose` is also blank).
- **Targeted fixes**: adjust only the responsible sentence (reaffirm rendering paragraph, rebalance deck color roles, strengthen `none` text enumeration, add calm-zone cue, or strip stray lockup motifs on lettering). Re-run by setting `status` back to `Pending` (or add `_v2` filename for variants).

## 9. Forbidden

- Prompts for `web` rows (handled by `image-searcher.md`), tag-soup prompts, globbing subdirectories, mixing renderings or inventing a separate image palette, brand names/HEX in subject prose, embedding editable copy/bullets/data in rasters, or placing images without updating manifest status.
