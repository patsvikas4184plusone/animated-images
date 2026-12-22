# Approved V9 visual effects: reference without source code

These are the artistic and numerical settings to preserve when implementing
matching effects elsewhere. Still images do not contain motion; recreate the
effects in the target animation tool. This pack does not include that runtime.
See the complete V9 record for dialogue and deeper production formulas.

## Natural tree face and gaze

- Authority: `images/approved-v9/scene-0.png`.
- Image coordinates: origin top-left; positive X right and positive Y down.
- Face area: (470, 434) to (704, 614).
- Keep the restrained V5-style face shaping; stronger V6/V7 turns were rejected
  because they distorted natural bark.
- V9 additionally translates feathered facial features 8 pixels screen right,
  toward the tree's own left and the boys, without another strong trunk warp.
- Eye artwork is translated 5 pixels down, 2 pixels lower than V8.
- Eye patch centers: (578, 504), (632, 504); each patch is 36 x 26.
- These are blended local edits, not a physical 3D turn. Physical centimetres
  on a display are not fixed image coordinates.
- Preserve the same gaze during the reveal, listening and speech; no sudden
  direction change at the continuation boundary.

## Mouth and speech

- Tree-only 2D lip-sync; do not animate boys' mouths.
- Mouth center (599, 556); patch 180 x 110.
- Rhubarb A-H viseme cues, X resting; localized feathered mouth deformation.
- Greeting movement intensity 0.95; later lines 0.65 to avoid overacting.
- Keep bark outside the mouth stable. No whole-face wobble.
- This is not a neural talking-face model or a fully rigged face.

## Insets and head direction

| Part | Outer frame position | Boys' head rotation from base |
|---|---|---|
| Leaves | (630, 210) | Base upward-listening pose |
| Trunk | (700, 405) | 9 degrees |
| Roots | (560, 665) | 32 degrees |

Outer size 282 x 192; illustration 270 x 180; six-pixel border; corner radius
12; border RGBA (255, 252, 235, 255). Preserve bodies and feet.
Restore background exposed by head movement from the clean forest plate.

Crossfades last 0.75 seconds:

| Transition | Start in full video |
|---|---|
| Continuation | 16.250 s |
| Leaves | 39.375 s |
| Trunk | 45.875 s |
| Roots | 51.750 s |
| All three together, same individual positions | 57.500 s |
| Insets disappear for Viaan's reply | 65.750 s |

Roots head pose remains during the combined display; base listening pose
returns in the ending. Do not move insets over the tree's face.

## Breeze

Very subtle localized flutter, not whole-tree sway:

- Regions: (190, 70, 480, 250) and (1660, 80, 1870, 300).
- Horizontal sine coefficient 0.8 pixels, period 6 s.
- Vertical sine coefficient 0.35 pixels, period 7 s.
- Subtract time-zero displacement so movement starts at rest.
- Sine-difference bounds before blending: 1.6 pixels X, 0.7 pixels Y.
- Soft elliptical foliage/color masks; protect blue sky.
- Do not animate trunks, labels, characters or inset illustrations with wind.

## Water

Localized waterfall ripple throughout, including the opening:

- Region (1190, 665, 1300, 775), 110 x 110.
- Soft ellipse alpha 130, blur 12 pixels.
- Gentle vertical mesh ripple with coefficient 2.8 pixels.
- Preserve surrounding rocks and forest; no background replacement.
- This is a stylized flow approximation, not a fluid simulation.

## Birds

Retain the opening's moving birds. Remove the bird baked into the held frame
at (1205, 74, 1237, 94), using the clean plate, so it does not freeze.

Replacement begins at 16.25 s. With elapsed continuation time e:

- Center X = 1220 + 27e.
- Center Y = 83 + 8 sin(0.8e).
- Wing displacement = 5 sin(7e).
- Dark two-pixel strokes, RGBA (27, 36, 36, 230).
- Three additional distant silhouettes fade in after the opening, drift at
  speeds 27/23/30 pixels per second and flap continuously.

## Labels, subtitles and framing

- VIAAN on elder brother's blue backpack; YUVAAN on orange jacket.
- Warm cream lettering with dark thin outline, matching approved frames.
- Subtitles are bottom-centered with speaker names and readable outline.
- No extra captions or labels in generated stills unless specifically asked.
- Fixed 1920 x 1080 composition, 24 fps, 68.625-second reference story.
- Warm forest light and all unrequested scene elements remain unchanged.
