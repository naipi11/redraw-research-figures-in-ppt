# Editable Research Figures for PowerPoint

Rebuild research figures from manuscripts, PDFs, and screenshots as editable PowerPoint slides. This agent skill covers native drawing objects, image provenance, data checks, and consistent figure updates across PowerPoint, Word, and PDF.

[Read the skill](SKILL.md)

## What it covers

- Rebuild labels, diagrams, and charts as native PowerPoint text, shapes, connectors, and charts. Use editable chart data when the underlying values are available.
- Keep photographs, point-cloud images, and published figure panels as separate picture objects. Record their sources and flag values or images that still need verification.
- Replace individual panels or figures while preserving the rest of an existing figure deck.
- Check the figures at their final manuscript size. When Word needs double-click editing, verify the embedded PowerPoint object on a copy of the document.

## Use with Codex

From your project root, clone the skill into the project's skills directory.

```sh
git clone https://github.com/naipi11/redraw-research-figures-in-ppt.git .agents/skills/redraw-research-figures-in-ppt
```

Then invoke `$redraw-research-figures-in-ppt` in Codex. Give it the manuscript or the source figure, any reference data or images you have, and the outputs you want. Other agents that support `SKILL.md` can load the file through their own skill mechanism. See the [Codex skills documentation](https://developers.openai.com/codex/skills) for supported installation locations.

### Example request

> Use $redraw-research-figures-in-ppt to rebuild Figure 5 from the attached manuscript. Keep the original panel layout and verified photographs. Make the labels and charts editable, and flag any values you cannot verify. Deliver the editable PPTX and update the figure in Word and PDF.

## License

[MIT](LICENSE)
