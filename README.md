# Aetherion typography update

Needs Python 3.10+ and Pillow.

## Run on its own (from this folder)
    python -m mingforge.typography --photo in.jpg --spec examples/typeset.json --mask mask.png --out out

The mask (white = subject, same size as the photo) is needed only if a level has "depth": "behind".

## Install into aetherion-studio (from the repo root)
    cp -r /path/to/aetherion-typography-update/{mingforge,examples,tests} .
    git apply /path/to/aetherion-typography-update/cli.patch

This adds `python -m mingforge.cli typeset` with the same options.
`export.py` is an unchanged copy of the repo's file, included so the folder runs alone.

## Pillow dependency

Pillow is a runtime dependency for the typography workflow. It provides the image I/O and pixel-processing operations used to open source photographs, read and write masks, preserve and manipulate image channels, and render/export the composed result. Install it with:

```bash
python -m pip install Pillow
```

The import name is `PIL` even though the package is installed as `Pillow`. The typography command requires Python 3.10 or newer.

## Golden Hour Collection visual direction

The Golden Hour Collection references supplied with this update show the intended campaign presentation: a restrained navy background, high-contrast serif collection typography, and warm green, amber, and orange circular portrait-inspired artwork. These are visual references, not evidence of neural image generation. Keep generated artwork, procedural artwork, and supplied reference images clearly distinguished in project provenance.
