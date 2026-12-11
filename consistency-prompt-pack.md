# Consistency Prompt Pack

## Scene image
```text
SCENE [NUMBER] — [TITLE]
Style: [APPROVED STYLE] | Aspect ratio: [9:16 or chosen format]
Characters: [CHARACTER IDs]
Action: [ONE CLEAR ACTION]
Environment: [LOCATION + DETAILS]
Composition: [SHOT SIZE + SCREEN POSITIONS]
Camera: [ANGLE]
Lighting: [DIRECTION + MOOD]
Props: [REQUIRED PROPS ONLY]
Continuity from previous scene: [STATE]
[PASTE LOCK FOR EACH CHARACTER]
Keep readable on a phone. Preserve clean silhouettes. No unrequested text.
```

## Image-to-video
```text
Animate the approved input frame for [DURATION].
Preserve exact identities, faces, proportions, clothing, colors, materials,
and composition.
Motion: [ONE SIMPLE CHARACTER ACTION]; expression: [CHANGE];
secondary motion: [SUBTLE DETAIL]; camera: [STATIC / SLOW PUSH / PAN].
Keep motion smooth. No redesign, face morphing, outfit change, palette shift,
flicker, duplicated limbs, or unrequested objects. End in a pose that connects
to the next scene.
```

## Targeted correction
```text
Correct only this issue: [MISMATCH]. Keep every other approved attribute
unchanged. Use the supplied reference as source of truth. Do not redesign
the character or alter composition unless necessary.
```

## Audit prompt
```text
Compare this output against the approved reference. Check face, silhouette,
proportions, hair, outfit, palette, signature details, duo height ratio, and
style. List visible mismatches only. Classify PASS, REVIEW, or FIX and suggest
the smallest targeted correction. Do not guess hidden details.
```

## Style recipes
Paper-cut origami: layered paper, crisp cut edges, subtle grain, soft dimensional shadows.
Wool felt: visible fibers, tactile layered felt, stitched details, warm light.
Stickman: clean readable silhouettes, expressive minimal face, clear gestures.
Whiteboard: confident hand-drawn line art, progressive drawing reveal, uncluttered board.
