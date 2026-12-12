# SGLang and RadixArk slides

[Start with SKILL.md](SKILL.md) to choose a workflow for your presentation.

## RadixArk

Use the official Google Slides template **MAKE A COPY | RadixArk Slide Templates**
for new talks. The [native workflow](references/google-slides.md) explains how
to find the template in Drive, copy it, edit matching dark or light slides
and verify the result. For PowerPoint delivery, export the finished copy as
PPTX. This keeps both formats aligned with the current template.

See the [layout index and logo guide](references/radixark.md) for slide
selection and the [official PNG and SVG wordmarks](assets/radixark/).

## SGLang

Use [Deck](sgl_deck.py) and the [SGLang design system](design-system.md) for
Python PPTX builds. Browse the example [PPTX](examples/example-deck.pptx)
or [PDF](examples/example-deck.pdf). To rebuild it from the repository root,
run `uv run examples/make_example.py`.

The [project logos](assets/), [QR generator](scripts/make_qr.py) and
[code card generator](scripts/carbonize.py) are included.

## Existing Google Slides

Provide the target link, pages to change and any style reference. The agent
[edits the target in place](references/google-slides.md) and preserves unrelated
slides. Native workflows require authorized Drive and Slides tools. The skill
supplies no credentials. Check video playback and audience access separately.

## Register as a Claude Code skill (optional)

```bash
ln -s "$(pwd)" ~/.claude/skills/sglang-slides
```

To publish it to the company skill marketplace, go through `rdxa-skills`' `/add-rdxa-skill` flow.
