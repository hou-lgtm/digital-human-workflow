# Digital Human Workflow

A local, two-track workflow for producing digital-human videos with an AI coding agent (Codex) driving the pipeline and a local video-generation model (H3) producing the footage.

> Status: actively being built and tested by the maintainer. This repository documents the implementation process — what was tried, what broke, and how problems were located — rather than presenting a finished product.

## What it does

The pipeline splits a digital-human video into **two independent tracks** that are generated, checked, and tuned separately, then composited:

1. **Digital-human track** — the presenter layer.
2. **Footage track** — generated video material with effects applied.

Effects come from an agent skill containing roughly 150 effects, mounted into the coding agent that executes the workflow. Footage is generated locally with the H3 video model, so no cloud generation quota is consumed.

## Why two tracks

- When the digital human fails (it does), only that track is re-run — the footage is not regenerated.
- Each track can be inspected frame by frame before compositing, which makes it possible to tell whether a defect comes from generation, matting/alpha, masking, or the composite itself.
- Parameters for the presenter and the footage can be tuned independently.

## Known issue: black holes on the face

The first digital-human track showed black holes around the mouth and nose. The track was re-run; verification of the fix is in progress.

Diagnostic checklist kept for this class of defect (same frame, three pieces of evidence):

1. The raw digital-human frame before compositing, placed on white and on green backgrounds.
2. The alpha channel image.
3. The mask overlay.

Reading the evidence:

- If the hole changes color with the background, it is most likely a transparent region showing the black background through.
- If it stays black on every background and the alpha is solid there, the masked region was probably not repainted.
- If the mask covers the nose, shrink the mask and add feathering before regenerating.

## Process log

Day-by-day implementation notes live in [docs/process-log.md](docs/process-log.md), including confirmed facts, open questions, and the pre-publish checklist. Unknowns are marked as unknown rather than guessed.

## Roadmap

- [ ] Fill in exact model/skill versions, licenses, and hardware parameters from the local project
- [ ] Document each track's inputs, outputs, frame rate, and compositing method
- [ ] Publish timing and resource-usage numbers for one full run
- [ ] Before/after frames for the face black-hole fix
- [ ] A minimal reproducible example

## License

To be decided once third-party components (effects skill, model) and their licenses are documented. Until then, all rights reserved by the maintainer; third-party components remain under their own licenses.
