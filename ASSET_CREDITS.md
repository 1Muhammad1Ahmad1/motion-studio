# Asset credits

## Characters
Microsoft Rocketbox Avatar Library, © Microsoft, released under the **MIT License** (licence file copied to
`assets/characters/rocketbox/LICENSE.md`). Source: github.com/microsoft/Microsoft-Rocketbox.

**2026-11-25: 77 more Rocketbox avatars** (same MIT licence, same repository): 33 adults (incl. two party outfits), 4
children and 40 professions. The list with file names, sizes and git hashes is in `setup/rocketbox-extra.json`, and
they are installed by `setup/fetch-rocketbox-extra.mjs`. The TGA textures are converted to JPG/PNG; nothing else is
modified. Each one is tagged in `catalog.json` from its rendered portrait (age, look, role, clothes, hair, headwear),
and those tags are used to cast characters as the prompt describes them. Seven are installed but marked
`"usable": false`, with the reason in `"why"`:
- five hide the face or mouth (a welding visor, a breathing mask, two surgical masks, a SWAT balaclava);
- one riot-police visor;
- one chef whose eyelash transparency is lost in conversion.

The portraits shown in the Character Studio (`<avatar>/portrait.jpg`) are rendered locally from the avatars themselves.

Installed avatars (facial-blendshape versions, `*_facial.fbx`): Male_Adult_15, Male_Adult_07, Male_Adult_03,
Female_Adult_06, Female_Adult_08, and (added 2026-11-21 for culturally neutral casting) Male_Adult_17 and
Female_Adult_05. `catalog.json` tags each one with a `culture` ("muslim" for the prayer cap and headscarf, otherwise
"neutral"). The chairs in seated scenes are procedural boxes made in code. Textures were converted from TGA to JPG/PNG by `setup/prepare_avatars.py`
(no other modification).

What these rigs provide (checked by loading them): an 81-bone 3ds Max Biped skeleton with spine (3 joints), neck,
head, clavicles, arms, **five fingers with three joints each**, legs; 175 blendshapes including the 15 Oculus visemes,
the 52 ARKit expressions and FACS action units. They are semi-realistic, game-quality CG humans, **not photorealistic**.

## Environments, props, textures
All sets (Pakistani living room, courtyard, classroom, office, hospital, street) and their textures (tiles, rug,
jali lattice, brick, wood, cloth, sky) are generated procedurally in `web/render/env.ts`. No third-party assets.

## Fonts
- Inter (© The Inter Project Authors), SIL Open Font License 1.1: titles, labels, English captions.
- Noto Nastaliq Urdu (© Google / Noto project), SIL Open Font License 1.1: Urdu captions and titles.
- Noto Sans Devanagari (© Google / Noto project), SIL Open Font License 1.1: Hindi captions, titles and clipper captions.
Licence texts: `assets/fonts/OFL-*.txt`.

## Motion graphics
Titles, scene labels, lower thirds, captions, infographics, icons, vignette, grain and end screens are drawn
procedurally in `web/render/overlay.ts`. No templates or third-party graphics.

## Music, ambience, sound effects
Generated procedurally at render time by `python/ms_worker.py` (synthesised pads and plucked notes, room tone, fan hum,
birds, crickets, traffic, cloth foley, whooshes and impacts for transitions). No samples and no copyrighted recordings are used.

## Clipper thumbnails
Built from frames of the user's own imported video, with text drawn by libass. No stock images.

## Voices
Synthesised locally; see MODEL_LICENSES.md.
