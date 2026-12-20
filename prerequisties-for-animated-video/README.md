# Prerequisites and workflow for the forest animated video

This guide describes a primarily open-source, local workflow for turning the
[forest-image story and assets](../forest-image-10-year/) into a continuous-looking
animated film. It uses the existing images and animations as references; it
does not assume that they are already separated into editable layers or that
the VM has any particular tool installed.

## What the film needs

The story follows two brothers who meet a friendly tree and learn about roots,
water, sunlight, photosynthesis and oxygen, then plant a sapling. The existing
Markdown files include GIF and WebP descriptions of the same scenes; these
are alternatives, not extra story scenes.

An initial target is a roughly three-minute, 2D/2.5D storybook film. Agree on
the final runtime, language, audience, resolution, frame rate and delivery
format before production. A suggested starting point is 1920 x 1080, 24 frames
per second and stereo sound.

## VM and access prerequisites

- **Compute:** A VM with 12 GB of GPU memory is a useful starting point for
  Blender and some local AI models, but does not guarantee that every model
  will fit. Model size, precision, resolution and other processes affect
  memory use. CPU rendering is an alternative, but may be slower.
- **System:** Check the OS, GPU model, driver and available system RAM before
  choosing builds. NVIDIA GPU rendering requires a compatible driver; that
  driver may not be open source.
- **Storage:** Check free space for source assets, model weights, intermediate
  frames, audio, project files and final renders. Image sequences can be large.
  Keep backups outside the working directory.
- **Access:** Provide authorized access to the VM and permission to install
  missing tools and download models. Do not put credentials in the repository.
  Offline operation is possible once all required tools and assets are present.
- **Display:** A desktop or remote desktop is helpful for artwork and animation.
  Blender can also render in background mode after the scene is prepared.

Example checks on a Linux VM:

```bash
cat /etc/os-release
nvidia-smi
free -h
df -h .
for tool in blender ffmpeg ffprobe krita rhubarb python3; do
  command -v "$tool" || echo "$tool not found on PATH"
done
python3 -c 'import PIL; print("Pillow", PIL.__version__)'
```

`nvidia-smi` applies to NVIDIA systems; use the GPU vendor's equivalent for
other hardware. A missing command on `PATH` does not prove that a tool is not
installed elsewhere. Record the actual versions and test GPU rendering and
model inference on the VM before committing to a production schedule.

## Tools and their roles

| Tool | Purpose | Requirement |
| --- | --- | --- |
| **Blender** | Assemble a layered forest, rig characters, animate faces and bodies, control the camera and lighting, and render image sequences. | Core animation and rendering tool. |
| **Python and Pillow** | Prepare and composite images, create diagrams and overlays, and automate frame processing. Pillow is a Python package; it does not replace character rigging or an editor. | Core for the proposed automation; Blender also includes Python for its own scripts. Check the Python environment used by each script. |
| **FFmpeg and FFprobe** | Encode image sequences and audio into video; inspect codecs, dimensions, frame rate and duration. | Core for assembly and delivery. |
| **Krita** | Paint or repair backgrounds, separate artwork into layers, and create mouth shapes and missing character poses. | Recommended for preparing artwork; another capable open-source image editor can be used. |
| **Rhubarb Lip Sync** | Analyze recorded dialogue and generate timed mouth cues. Map the cues to the tree's mouth shapes in Blender or another animation setup. | Recommended for automatic 2D lip-sync; manual keyframing is an alternative. Check language support and correct cues by eye. |
| **Audacity** | Record and edit dialogue, remove unwanted noise, and prepare audio for mixing. | Recommended; another open-source audio editor can be used. |
| **Kdenlive** | Edit rendered shots, align dialogue, music and sound effects, and review transitions. | Recommended; Blender's Video Sequence Editor is an alternative. |
| **Local AI text model and inference runtime** | Help draft the script, storyboard, shot descriptions and production code. A human must review the story, science and generated code. | Optional; use models already available on the VM if suitable. |
| **Local text-to-speech or voice recordings** | Provide voices for the tree and the two brothers. For example, an appropriately licensed Piper voice may be used for local speech synthesis; recorded performers are an alternative. | Audio source required; AI speech is optional. Verify language, voice quality and the license of each model and voice. |
| **Local speech recognition** | Transcribe or check dialogue timing; for example, a suitable Whisper implementation can assist with transcription. | Optional; it does not replace lip-sync cue generation or review. |
| **Git** | Version scripts, shot plans and small project files; coordinate changes and retain history. | Recommended. Use suitable large-file storage or external backups for large binary assets. |

The tools above are open source, but check the licenses of individual model
weights, voices, fonts, music, sound effects and other assets separately. Do
not assume every downloadable AI model or voice permits commercial use.
Obtain consent before cloning a person's voice.

## Story and shot plan

The existing files provide the story beats and visual references. This is a
proposed sequence, not a finished script:

1. **Forest and introduction:** Travel along the forest path, reveal the
   friendly tree, and introduce the brothers.
2. **Roots and water:** The boys notice the roots; show water in moist soil
   moving into the tree and up the trunk.
3. **Sunlight and leaves:** Follow the water into the canopy and show leaves
   receiving sunlight and carbon dioxide.
4. **Food and oxygen:** Explain that photosynthesis makes sugar for the tree
   and releases oxygen. Use clear, animated diagrams where helpful.
5. **Why oxygen matters:** Show the children and animals breathing, and
   explain that oxygen helps cells release energy from food. Plants also
   exchange gases; some organisms can live without oxygen.
6. **A greener Earth:** Return to the forest, thank the tree and plant a
   sapling together.

Write dialogue and timings for each beat, then review the science and wording
for the intended audience. The existing images sometimes include framed
insets or arrows; decide whether to reuse them or recreate clean animated
overlays instead of showing duplicate diagrams.

## End-to-end production workflow

1. **Audit and plan.** Inventory the forest images, SVGs, GIFs and WebPs;
   inspect their actual resolution, appearance and editability. Check rights
   and identify gaps. Select the target runtime, delivery settings and style.
2. **Write and storyboard.** Draft and review dialogue, shot descriptions,
   character actions and transitions. AI can help, but review its output.
   Record shot IDs, durations, required assets and camera positions.
3. **Build a visual bible.** Lock the tree's blue eyes and friendly face, the
   older brother's blue hoodie and backpack, the younger brother's yellow
   hoodie, the forest layout and warm lighting. Establish character scale,
   positions and camera direction so consecutive shots match.
4. **Prepare assets and rigs.** Separate or recreate backgrounds, foreground,
   characters, tree face, roots and diagrams as needed. Build reusable
   character rigs and mouth shapes in Blender. Existing flattened images may
   need repainting; do not assume SVG files contain usable separate layers.
5. **Produce dialogue and audio.** Record or synthesize separate lines for the
   tree and each brother. Edit and approve the performances before lip-sync.
   Prepare forest ambience, effects and appropriately licensed music.
6. **Create an animatic and pilot.** Assemble timed stills and dialogue to
   check pacing. Produce a 15–30-second fully animated pilot covering a
   character interaction and a transition. Review the look, audio and render
   performance before animating the entire film.
7. **Animate and lip-sync.** Animate reusable rigs and camera moves in Blender.
   Generate mouth cues from the approved voice tracks with Rhubarb, map them
   to mouth shapes and manually correct expressions and timing. For shots of
   the boys from behind, visible mouth animation may not be necessary. Use
   Pillow for suitable 2D diagrams, overlays or frame compositing.
8. **Connect the shots.** Preserve character positions, scale, light and
   eyelines across cuts. Use motivated camera moves, such as following water
   from the roots into the leaves. Carry ambience, music and dialogue across
   transitions. Render short overlaps or matching frames when useful; avoid
   relying on automatic morphs to hide inconsistent artwork.
9. **Render and edit.** Render Blender shots as numbered image sequences so
   interrupted renders can be resumed. Assemble shots and audio in the editor,
   balance dialogue and music, and use FFmpeg for the final encode.
10. **Review and deliver.** Watch the entire film at normal speed and inspect
    transitions, character appearance, lip-sync, scientific diagrams and audio
    levels. Use FFprobe to verify output duration, frame rate, resolution and
    audio. Deliver the agreed video, plus project files, audio stems and
    licenses if requested.

## What still needs to be supplied or confirmed

- Access to the actual VM and the results of the hardware and tool checks.
- Approval of the script, language, voices, runtime and target audience.
- Rights to use the existing artwork and any additional voices, models, music
  and sound effects.
- A decision on who creates or approves asset layers, animation and audio.
- A pilot review before estimating the full production schedule.

The pipeline can produce a continuous-looking film, but automated tools alone
cannot guarantee seamless characters or transitions. Expect human review and
iteration, particularly if generated images or video clips are introduced.
