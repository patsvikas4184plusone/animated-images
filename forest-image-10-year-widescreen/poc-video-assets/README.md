# Photosynthesis brothers: retained V9 asset bundle

This folder is a copy of the complete V9 project and its source references.
The originals in `animated-videos-from-images` have not been moved or deleted.

## Contents

- `inputs/`: approved opening video, dialogue WAVs and audio mix, timing,
  original inset artwork, cached Rhubarb cues, fonts and font license.
- `opening-project/`: editable opening config, images, walking and response
  layers, and audio.
- `script/create_complete_forest_story.py`: all current composition and effect
  logic, including tree eyes/face, lip-sync, head reactions, water, birds,
  breeze, names, subtitles, encoding and GPU reporting.
- `source-references/`: all top-level image files and Markdown references
  copied from the containing source-image folder.
- `reference/v9/`: final video, subtitles, prepared scene images, mouth cues,
  logs, render manifest and GPU measurements.
- `src/`, `render.py`, `pyproject.toml`: renderer sources for rebuilding the
  original opening; these do not replace the standalone complete-story script.
- `photosynthesis-brother-video-details.md`: detailed V9 production record.
- `bundle-inventory.json`: checksums and sizes of copied files.

Regenerable large intermediate mouth/nature/breeze MOV caches are omitted.
Their generation logic and all inputs are included. Old versions are omitted.

## Render a new copy

From this folder, with Python, Pillow 11.3.0, FFmpeg with libass, and FFprobe:

```bash
python3 script/create_complete_forest_story.py --output renders/v9-reproduction
```

The output directory must not already exist. Cached alignment avoids requiring
Rhubarb or downloading models. Voices are synthetic; the effects are stylized
2D animation, not neural talking-face generation.

To rebuild only the original opening from the preserved layers, install the
Blender renderer's runtime dependencies and run:

```bash
python3 render.py render opening-project/story.json --output-root renders/opening
```

The copied `README.txt` and detailed production document preserve the source
project's historical paths and commands. Here, use the commands above:
`src/` is inside this bundle, and the retained delivered video is at
`reference/v9/video.mp4`, not under `renders/`.

Absolute paths in the copied render metadata are historical provenance.
Operational inputs resolve relative to this bundle. The original
`package-manifest.json` checks the source package; `bundle-inventory.json`
inventories this expanded transferred bundle.

Future `renders/` and Python caches are ignored. The retained V9 reference
video and assets are included in Git.
