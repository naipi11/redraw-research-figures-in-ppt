---
name: redraw-research-figures-in-ppt
description: Use when AI-generated or raster research figures from manuscripts, Word files, PDFs, or screenshots need to be rebuilt as editable PowerPoint figures. Also applies to source verification, data checks, targeted figure replacements, and updates to manuscripts or figure decks that require double-click editing in Word.
---

# Redraw research figures as editable PowerPoint slides

Deliver an editable PPTX. Rebuild text, diagrams, and charts as native PowerPoint objects. Keep photographs and images sourced from publications as separate picture objects that can be moved, cropped, and replaced independently. Update Word, PDF, or the figure deck as requested.

## Check inputs and scope

- Match the original artwork, manuscript text, data, references, and replacement slides by figure number, caption, and content. Verify the panel order and confirm which manuscript figure each supplied slide corresponds to.
- Establish whether the user wants a faithful redraw, a targeted edit, or a redesigned composition. For a faithful redraw, preserve the layout and information hierarchy. For a targeted edit, work from a copy of the latest version and compare the affected area and surrounding content with the prior version.
- Record the panels, evidence for numerical values, original image locations, sources, and permissions for each figure. If a figure, caption, and body text disagree, check the source tables, units, denominators, test conditions, and rounding. When the evidence is incomplete or manuscript text is locked, document the discrepancy in the review deliverable and continue with the parts that can be verified.

## Choose an object type for each element

| Figure element | PowerPoint implementation |
| --- | --- |
| Headings, panel labels, axis text, values, and legends | Use native text boxes or chart labels so the text can be selected and edited. |
| Arcs, frames, arrows, inset outlines, and mechanism diagrams | Use native shapes, connectors, or freeforms. Group by panel where useful and keep individual components editable. |
| Line charts, bar charts, scatterplots, and data tables | Use native charts with embedded data sheets or native tables when reliable data is available. When the screenshot is the sole source, a visual reconstruction may be appropriate. Label values estimated from the image and flag exact values for verification. |
| Photographs, point clouds, published experiment images, and contour plots | Insert separate picture objects at their original pixel resolution and aspect ratio. Make external labels, annotations, tick marks, and leader lines editable as needed. |

Map panel boundaries and object positions against the reference. For complex outlines, trace the contour segment by segment or extract contour points and convert them to a native freeform. Check gaps, intersections, and connections. Preserve the original color scale and value-to-color mapping of contour plots. A full reference image can sit on a temporary background layer during tracing. Remove that layer before delivery.

## Restore sourced images

- Reuse verified picture objects from an earlier version, or obtain the corresponding region from the publisher's figure, a project archive, or author-supplied material. Verify the figure and panel numbers, crop boundaries, and reuse permissions. Credit the source in the figure, caption, or location specified for the deliverable.
- If the original is unavailable and the user allows a crop from the manuscript, preserve the pixels in the cropped region and record the manuscript figure number and crop location. Label it “Original image pending verification” in the figure, caption, or review notes as appropriate. Identify photographs, point-cloud reconstructions, simulations, and schematics accurately in titles and captions.
- When a replacement slide contains placeholders for photographs or reconstructed images, match each slot against the prior version and the original publication. Restore the verified asset and add its label. Identify the specific locations of any remaining missing assets in the review draft.

## Build, proof, and deliver

1. **Create an editable source for each figure.** Use desktop PowerPoint or a tool capable of generating native objects, such as `python-pptx`, `PptxGenJS`, or a presentation tool available in the environment. Use the same source figure to update related outputs. Deliver individual PPTX files and a combined figure deck as requested. When replacing one figure, preserve the content and layout of the other slides.
2. **Adjust the layout at final size.** Check heading and label sizes at the actual manuscript figure width, and keep sizes consistent within each level. When enlarging text, check clearance around frames, dashed lines, arrows, tick labels, and adjacent columns. Adjust positions and box widths before changing type sizes as needed. When fitting a figure proportionally to a different slide canvas, verify font sizes, text margins, and stroke widths. Apply black text or muted Morandi colors to the relevant labels and frames when requested.
3. **Synchronize the manuscript.** If Word needs to open the figure for editing on double-click, embed the single PowerPoint slide as an object, commonly of type `PowerPoint.Slide.12`. Synchronize the embedded content, its preview, and its display dimensions. When exporting PDF, retain vector text and lines where possible. Preserve captions and pagination as the manuscript requires. For anonymous review files, check author information, metadata, and embedded attachments.
4. **Package the requested files.** Use clear version names. Check that the manuscript, figure deck, individual figures, and archive contain matching versions and figure numbers.

## Verify the deliverables

- **PPTX.** Open the file in PowerPoint or a compatible editor. Edit a text box, select individual shapes, and confirm that picture objects can be replaced independently. For charts described as having editable data, open and check the data sheet. Look for clipping, empty placeholders, incorrect legends, awkward line breaks, and overlaps.
- **Word.** On a separate copy, double-click the object or activate it through Word automation with `OLEFormat.Activate()`. Confirm that the PowerPoint shapes are accessible. Edit a native text box and then restore it. If persistence matters, save and reopen a separate test copy. Verify that testing left the deliverable file untouched. Report the verification scope accurately if only package structure or appearance could be checked.
- **PDF.** Render the affected pages from the actual delivery file. Compare their figure content, size, position, and captions with Word. When replacing a vector graphic inside a PDF, check the rendered bounds and transformation for duplicate scaling that could reduce it to a thumbnail. For targeted edits, also check the surrounding text and unaffected figure pages.

## Example

A replacement for Figure 5 has three empty slots in its upper-left panel for a bridge panorama, an inspection platform, and a point-cloud reconstruction. Match the earlier deck's assets to their published sources, restore the three corresponding images, and credit each one. If the percentage in the new figure has a different meaning from the approved manuscript text, record both phrasings and the available evidence, then resolve it within the user's authorized scope. Check that the images appear in the figure deck, Word, and PDF. Test double-click editing in a copy of the Word file.
