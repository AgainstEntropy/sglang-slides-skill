---
name: sglang-slides
description: Create or restyle SGLang, SGLang-Diffusion, Miles and RadixArk presentations. Use for SGLang Python PPTX builds, RadixArk talks and PowerPoint exports from the official Google Slides template, native edits to existing Google Slides, and slide logo updates.
---

# SGLang and RadixArk presentations

## Choose the style

Honor the user's reference and the existing deck first. Change only the requested
slides or objects. A logo replacement alone keeps the current layout and type.

- **RadixArk** company presentations and talks using the new branding follow
  [RadixArk templates and assets](references/radixark.md). Use the requested
  dark or light family. For a new RadixArk talk without a preference, start with
  dark, the template's first family. Both use the horizon cover.
- **SGLang** project talks follow the [SGLang design system](design-system.md).
  Keep this style for SGLang-Diffusion and existing project builds unless a
  company template is requested. For mixed topics such as Miles on SGLang,
  follow the presenting brand. A product mention alone doesn't call for a second logo.

Never invent measurements. Cite the source and setup for published numbers,
distinguish them from the speaker's results and mark missing data explicitly.
Replace template figures and speaker placeholders before delivery.

## Choose the workflow

- **New RadixArk talk** — follow the [native Slides workflow](references/google-slides.md)
  to copy the official Google Slides template and edit the copy. The live
  template is the sole design source. Deliver the verified Slides link by
  default. For PowerPoint, [export the finished talk](references/google-slides.md#powerpoint-export)
  from Google Slides. If access is missing, request it before proceeding.
- **Existing Google Slides** — [edit the target in place](references/google-slides.md)
  unless a copy is requested. Keep reference decks read-only and avoid PPTX
  round trips. Use the same export step if the user asks for PowerPoint.
- **SGLang PPTX** — use [Deck](sgl_deck.py) and the workflow below. Coordinates
  are in **inches**. The Calibri, warm accent and teal rules apply to SGLang only.

Use the requested destination or the format of the target artifact. Distinguish
a style reference from an edit target. Ask if the destination remains unclear.

## SGLang PPTX workflow

1. Read [the project design system](design-system.md) for tokens and layout patterns.
   [The example deck](examples/example-deck.pptx) shows nine patterns across
   seven slides. See [the build script](examples/make_example.py) for their code.
2. Write a build script using the actual skill directory on the import path.

   ```python
   # /// script
   # requires-python = ">=3.10"
   # dependencies = ["python-pptx>=1.0", "qrcode[pil]"]
   # ///
   import sys
   from pathlib import Path
   root = Path("/path/to/sglang-slides-skill").resolve()
   sys.path.insert(0, str(root))
   ASSETS = root / "assets"
   from sgl_deck import Deck, ACC, ACC2, INK, SUB, MUT, LINE, PANEL, TINT, TINT2, MX, CW, W

   d = Deck(author="…", title="…")
   s = d.slide()                # white background + automatic page number (none on the title slide)
   d.eyebrow(s, "SECTION")      # small all-caps label, top left
   d.title(s, "Slide title")
   d.lead_bullets(s, [("Bold lead — ", "gray explanation"), …], x=MX, y=1.6, w=6.4, h=4)
   d.save("out.pptx")
   ```

3. Run `uv run build.py` in the talk workspace and follow the
   [build QA checklist](design-system.md#5-qa-process-after-every-build).

## SGLang API cheat sheet

| Need | Call |
|---|---|
| New slide (white + page number) | `s = d.slide()` |
| Eyebrow / title | `d.eyebrow(s, "FEATURES")` / `d.title(s, "…")` |
| Row of big numbers | `d.stat_row(s, [("37", "pipelines"), …], y=1.4)` |
| Term–explanation list | `d.lead_bullets(s, [(lead, rest), …], x, y, w, h)` |
| Plain bullets | `d.bullets(s, ["…", …], x, y, w, h)` |
| Mixed rich text | `d.rich(s, [(txt, {"bold":1,"color":ACC,"br":1}), …], x, y, w, h)` |
| Card / panel | `d.card(s, x, y, w, h, fill=PANEL, line=LINE, dash=False)` |
| Diagram box / arrow / triangle / ellipse | `d.box` / `d.arrow` / `d.tri` / `d.ellipse` / `d.line` |
| Table (no blue banded style) | `d.table(s, rows, x, y, col_w=[…], row_h=0.6)`; a cell may be `(text, {"bold","color","fill","align"})` |
| Code block | **carbon image**: `uv run scripts/carbonize.py <snippet> <out.png>` → `d.image(s, png, x, y, w=…)` (height follows width automatically); offline fallback `d.code_panel()` |
| Image / logo | `d.image(s, ASSETS/"sglang-logo.png", x, y, w=…)` |
| QR code (generated on the spot) | `d.qr(s, url, x, y, w, caption="…")` |

## Assets

For RadixArk use the [logo guide](references/radixark.md#logos).
For SGLang use `assets/sglang-logo.png`, `assets/sglang-logo-square.png` or
`assets/sgl-diffusion-logo.png`. Set only the width to preserve proportions.
Generate a standalone QR with `uv run scripts/make_qr.py <url> <out.png>`.
