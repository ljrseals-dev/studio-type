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
