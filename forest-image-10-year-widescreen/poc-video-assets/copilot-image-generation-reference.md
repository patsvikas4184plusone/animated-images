# Copilot brief: generate consistent forest-story images

## Master references

- Composition and approved face/gaze: `images/approved-v9/scene-0.png`.
- Leaf inset and looking-up pose: `images/approved-v9/scene-1.png`.
- Trunk inset and intermediate head pose: `images/approved-v9/scene-2.png`.
- Roots inset and downward head pose: `images/approved-v9/scene-3.png`.
- Combined insets: `images/approved-v9/scene-4.png`.
- No-inset ending: `images/approved-v9/scene-5.png`.
- Clean forest: `images/opening-artwork/forest-background.png`.
- Original illustrations and prompts: `images/originals/`.
- Reusable cutouts: `images/character-layers/`.

## Locked identities and composition

Create a matching 1920 x 1080, 16:9 illustration. Preserve the reference's
warm, richly detailed, colorful forest illustration style, lighting, palette,
camera, scale and perspective. Do not reinterpret it as photorealism.

The friendly tree stands on screen left, rooted into the forest floor.
Its face is integrated into the natural bark, not pasted on as a human head.
Preserve trunk shape, bark grain, roots, branches and canopy. Keep the distant
mountains, sky, waterfall, stream, path and surrounding foliage in place.

Viaan is the older, taller brother in a blue jacket and backpack. Yuvaan is
the younger, shorter brother in orange. Preserve hair, skin tones, clothes,
relative heights, body proportions and their positions from the actual
reference images. They stand screen right, backs/side profiles toward camera,
looking toward the tree. Do not add front-facing faces or change their mouths.
Their back labels read VIAAN and YUVAAN; use the approved image as spelling and
placement reference. If text generation is unreliable, leave clean label
areas and add exact lettering afterward rather than inventing misspellings.

The tree looks slightly down and toward its own left, which is screen right
toward the brothers. Match V9's restrained gaze. Do not exaggerate the turn,
stretch the bark, bend the trunk, lower the whole face, or squash the eyes.

## Reusable request template

> Use the attached approved V9 forest image as a strict visual reference.
> Generate one matching 1920 x 1080 frame. Preserve the same tree, brothers,
> clothing, character scale, positions, forest layout, waterfall, mountains,
> camera, lighting and illustration style. Change only: [SPECIFIC CHANGE].
> Keep the tree's natural bark and subtle downward-right gaze toward the
> boys. Keep all unrequested areas unchanged. Do not add characters, text,
> objects or camera changes. Use localized editing of the reference wherever
> possible rather than recreating the whole background.

Attach the actual image files; mentioning a path alone is insufficient if
Copilot or its image tool cannot access the folder.

## Insets and poses

Insets must stay between the tree and boys without covering the tree's face.
Use warm off-white rounded borders and the approved scene as the authority.

| Part | Frame top-left | Outer size | Boys' visual reaction |
|---|---|---|---|
| Leaves | (630, 210) | 282 x 192 | Look upward toward leaves |
| Trunk | (700, 405) | 282 x 192 | Gently lower the head direction |
| Roots | (560, 665) | 282 x 192 | Look farther down toward roots |

Show all three together only when requested, keeping each original position.
Do not resize or relocate the boys to make space. Keep feet and bodies fixed.

## If replacing the brothers with sisters

This is an intentional new character design, not an already prepared asset.
Request consistent elder/younger sister reference sheets and matching rear,
walking, listening and inset-looking poses before making all scene variants.
Specify names, clothes and ages explicitly instead of assuming them. Keep
the approved environment and tree unchanged unless separately requested.

## Acceptance checks

- Compare against the attached base, not only the written prompt.
- Confirm dimensions, camera, environment, palette and lighting match.
- Confirm identities, back labels and character scale are consistent.
- Inspect bark and eye shapes at full resolution; reject excessive warping.
- Confirm gaze targets the boys or requested inset.
- Confirm inset content, border, position and size match.
- Check hands, feet, hair edges and transparent cutout boundaries.
- Reject unexpected objects, captions, watermarks and extra people.
- Record any unavoidable generative differences rather than claiming exact
  continuity. For strict continuity, composite preserved layers.
