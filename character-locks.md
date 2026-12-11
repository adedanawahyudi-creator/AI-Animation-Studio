# Character Locks

## FULL LOCK — hero frame / first generation
```text
CHARACTER IDENTITY LOCK — [CHARACTER_ID]
Use the supplied reference images as the primary identity source.
Reproduce the same character, not a reinterpretation.
Preserve exactly:
- face and head silhouette: [CIR]
- eyes, brows, nose, mouth: [CIR]
- hair/headwear: [CIR]
- body silhouette and proportions: [CIR]
- signature clothing and palette: [CIR]
- distinctive features/accessories: [CIR]
- relative height and scale: [CIR]
Allowed to change: expression, pose, gesture, camera, scene action and environment.
Do not redesign, age-shift, recolor, change wardrobe, or add unapproved details.
```

## COMPACT LOCK — repeated prompts
```text
Keep [CHARACTER_ID] identical to the supplied reference: same face, silhouette,
proportions, hairstyle, outfit, signature features, and exact palette.
Only vary the requested expression, pose, camera, and scene action.
No redesign, wardrobe changes, extra accessories, or identity drift.
```

## HARD CONSTRAINTS — correction / image-to-video
```text
Preserve exact reference face, body design, clothing, colors, proportions,
and identifying details. No face morphing, flicker, age shift, extra or
missing accessories, or design changes. Motion may change pose and expression
only; it must not alter character identity.
```

## DUO LOCK
```text
Keep [CHARACTER_A] and [CHARACTER_B] consistent with their own references.
Preserve their established height ratio, scale, palettes, and outfits.
Never transfer facial features, clothing, or colors between them.
```

Negative prompt fragments (where supported): different character design, altered face, changed hairstyle, wrong outfit, wrong palette, inconsistent proportions, duplicated character, extra limbs, unwanted accessories, style drift, flickering identity.
