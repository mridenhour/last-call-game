# Character rig specification

Values taken from the Python prototype, for the TypeScript/Skia port. Units are figure-space pixels
unless stated. Where a value could not be recovered it is marked **not recorded**; the prototype's
full source is in the chat history.

## Palette

| Name | Hex | Use |
|---|---|---|
| INK | `#1b1410` | outlines, black garments, night |
| RED | `#b5311f` | first ink |
| PAPER | `#efe2c4` | cream stock |
| MUST | `#d9a23c` | mustard spot colour, interior light |
| WHITE | `#fbf5e6` | eyes, teeth, glass, bursts |
| mouth interior | `#4a120c` | open mouths |
| dark red text | `#8f2416` | red text on paper (contrast) |

Fonts in the mock-ups: Alfa Slab One (headings, buttons, stamps), Courier Prime (body, speech).

## Figure space

- Origin at the centre line. Feet on the ground at y = 440. Head top about y = -21.
- Landmarks: head pivot (0, 66), shoulder y = 96, hip (0, 214), knee y = 330, ankle y = 424.
- Screen placement: `translate(x, y) scale(s) rotate(rot) translate(-pivot)`. Pivot is the feet (0, 440)
  for standing figures and the hip (0, 214) for action poses.
- Height to scale: `s = heightInches * pixelsPerInch / 440` (door scene uses 6.2 px per inch).
- Three part groups: `leg` (no extra transform), `up` (torso and arms: `rotate(tt)` about the hip),
  `head` (`rotate(tt)` about the hip, then `translate(hx, hdy)`, `rotate(ht)` about (0, 66), `scale(dir, 1)`).
- Side-on bodies are narrowed with `scale(bw, 1)` on `leg` and `up`: 0.84 for profile, about 0.9 for three-quarter.

Build half-widths (shoulder, waist, hip): slim (38, 27, 31), average (44, 32, 35), broad (52, 40, 40).

## Drawing rules

- Ink outline 2.2. Limbs are an ink stroke of width `w + 4.4` under a colour stroke of width `w`
  (fingers use `w + 3`).
- Mis-registered plate: the red and mustard shapes are drawn again offset (2.6, 1.9) at 0.5 opacity.
- Shading is two tiers of halftone dots in screen space, on the side away from the light: light dots from
  x > 5, heavy dots from x > 18 in figure space. Skin is excluded from the heavy tier. Eyes, teeth, cards
  and glass are knocked out of the shading.
- Black limbs on black bodies get a thin paper highlight line along both segments.

## Named arm poses (front view)

`sw` = shoulder half-width, `ww` = waist half-width. Each entry is elbow, then hand; x is mirrored for the left arm.

| Pose | Elbow | Hand | Hand shape |
|---|---|---|---|
| down | (sw+3, 165) | (sw+1, 228) | relaxed |
| pocket | (sw+9, 164) | (20, 204) | hidden |
| raise | (sw+12, 158) | (sw+34, 120) | grip |
| toast | (sw+18, 140) | (sw+30, 86) | grip |
| phone | (sw+6, 166) | (sw-17, 178) | phone |
| hip | (sw+18, 150) | (ww+4, 188) | relaxed |
| clutch | (sw+5, 162) | (sw-8, 204) | relaxed |
| cross | (sw+4, 160) | (-(sw-24), 150) | hidden |
| plead | (sw+9, 160) | (sw+30, 178) | open |
| neck | (sw+25, 74) | (24, 52) | relaxed |
| fist | (sw+22, 152) | (sw+31, 106) | fist |
| shrug | (sw+15, 154) | (sw+34, 146) | open |
| chin | (sw+5, 158) | (11, 84) | relaxed |
| wave | (sw+16, 120) | (sw+28, 70) | open |
| stiff | (sw+7, 166) | (sw+12, 226) | fist |
| point | (sw+16, 132) | (sw+42, 116) | point |
| card | (sw+10, 160) | (sw+30, 148) | pinch (holds ID) |
| table | (sw+12, 160) | (sw-16, 186) | relaxed |
| gtable | (sw+10, 158) | (sw-4, 178) | grip |
| jab | (sw+18, 128) | (sw+46, 104) | fist |

Two named poses blend linearly on elbow and hand; the hand shape switches at the halfway point.

## Hands

Drawn in local space: wrist at the origin, +x toward the fingertips, rotated to the forearm angle,
mirrored in y for the left side, and scaled by `max(1, armWidth / 19)`.

- Fist body: `M-4,-7 L8,-9.4 C12,-10.4 16,-9 17.4,-6 L18.6,5 C18.6,8.6 16,10.6 12,10.6 L4,10 C0,9.4 -3,8 -4,7 Z`
- Fist thumb (drawn last): `M2.5,6 C4.5,2.4 10.5,1.8 14.6,3.8 C16.8,5.2 16.4,9 13.2,9.8 C9,10.6 4.6,9.6 2.5,6 Z`
- Fist knuckle and finger lines: `M12.4,-8.6 Q11,-2 12.2,3 M12.6,-5 L18,-4.7 M12.4,-1.2 L18.4,-1 M12.3,2.6 L18.5,2.9`
- Relaxed: palm `M-4,-6.5 C2,-8.5 9,-8.5 13.5,-6.5 C17.5,-4.5 20.5,-1.5 20.5,1.5 C20.5,5.5 16.5,8 11.5,8.2 C6,8.6 0,8 -4,6.5 Z`,
  thumb `M2,-6.5 C3.5,-11.5 9.5,-12.5 11.5,-9 C11,-7.2 6,-6.6 2,-6.5 Z`, three short finger lines.
- Open: five curved finger strokes of width 4.2 (`M9,-5.5 Q15,-9 20,-11.5`, `M11,-2 Q18,-3.6 24,-4.4`,
  `M11,2 Q18,2.4 24,2.6`, `M9,5.5 Q15,7.6 20,9.4`, thumb `M2,-5.5 Q4,-11 8,-15`) over a rounded palm.
- Point: index stroke `M11,-5 Q20,-6.8 29,-6.2` (width 4.4) under the fist body and thumb.
- Grip (not rotated): glass `M-8,-30 L10,-30 L8.4,7 L-6.4,7 Z`, drink `M-7,-21 L9,-21 L8,6 L-6,6 Z`,
  one wrapped hand shape across the glass from y = -9 to 6 with three finger lines.
- Pinch: fist holding a tilted ID card `M3,-16 L29,-20 L31,-4 L5,0 Z` with a photo square and three text lines.
- Phone (not rotated): phone `M-8,-25 L7,-26 L9,4 L-6,5 Z` over a round hand, thumb stroke across.

## Heads

| View | Outline |
|---|---|
| Front | `M-24,26 C-25,6 -14,-2 0,-2 C14,-2 25,6 24,26 C24,42 16,58 6,63 C2,65 -2,65 -6,63 C-16,58 -24,42 -24,26 Z`, ears at (±25, 32) r 4.8 |
| Three-quarter | `M-23,25 C-25,5 -13,-3 1,-3 C14,-3 24,5 24,20 C24,25 26,29 25,34 C24,38 23,40 23,43 C21,52 16,60 9,63 C5,65 1,65 -3,63 C-13,58 -22,43 -23,25 Z`, near ear at (-18.5, 33) r 5.2 |
| Profile | `M-21,24 C-24,4 -10,-4 3,-4 C13,-4 19,2 20,12 L21,22 L19.5,27 L28,41 L21.5,44 L23.5,49 L20.5,52 L22.5,57 C22,62 19,66 13,66 C7,66 1,64 -3,60 C-8,62 -12,58 -13,52 C-19,46 -22,36 -21,24 Z`, ear at (-5, 33) r 5.6 |

Three-quarter and profile are drawn facing right and mirrored with `dir = -1`.
Hair (short, slick, bun, messy, long), cap, beanie, beard and glasses each have a variant per view; their
paths are **not recorded** here.

## Face

Eye line y = 30. Mouth line y = 54.

| View | Eyes (centre x, half-width) | Mouth centre x, half-width | Nose |
|---|---|---|---|
| Front | (-11, 6.8), (11, 6.8), shifted by `turn * 5.5` | `turn * 5`, 8 | short L from the eye line |
| Three-quarter | (-5, 6.6), (13.8, 4.7) | 7, 6.6 | wedge `M8,33 L15,45 L8,47` |
| Profile | (12.5, 5.2) | at the face edge, x about 22 | nostril only |

Each eye is an almond clipped to its own shape, with pupil, eyelid, lash line and brow. The expression dials are:

- `brow` = (inner offset, outer offset, raise)
- `open` = eye openness (1 is normal)
- `lid` = 0 to 1, how far the lid is down (1 is a blink)
- `gaze` = (x, y), each about -1 to 1
- `pupil` = radius (2.7 normal)
- `mouth` = one of flat, smile, smirk, frown, snarl, bite, wobble, open, grin, grit
- flags: `sweat` (0 to 3 drops), `shock` (radiating lines), `vein` (anger mark), `blush`, `bubbles`

Presets with recorded values:

| Preset | brow | open | gaze | pupil | mouth | flags |
|---|---|---|---|---|---|---|
| neutral | (0, 0, 0) | 1.0 | (0, 0) | 2.7 | flat | |
| nervous | (-3.6, 2.2, 1.5) | 1.15 | (-0.9, 0.15) | 2.7 | bite | sweat |
| caught | (-1.5, -1.5, 5.5) | 1.6 | (0, 0) | 1.9 | open | sweat, shock |
| angry | (5, -2.4, -1.2) | 0.8 | (0, 0) | 2.7 | snarl | vein |
| exasperated | (4, -1, 2.5) | 1.1 | (0, -0.6) | 2.7 | grit | vein |

Presets down, smug, drunk, plead, cool and grin exist; their values are **not recorded** here.

Mouth shapes (front; `X(d)` = mouth centre + d scaled by half-width / 8; `my` = mouth line):

- grin: mouth `M X(-7.5),my-2.6 Q X(0),my-0.8 X(7.5),my-2.6 Q X(5),my+4 X(0),my+4 Q X(-5),my+4 X(-7.5),my-2.6 Z` filled dark,
  with a thin white tooth band along the top lip.
- snarl: `M X(-7),my+2.6 Q X(0),my-3.6 X(7),my+2.6 Q X(0),my+0.6 X(-7),my+2.6 Z` filled dark, no teeth.
- grit: a wide block of white teeth with three dividers. Use only for exasperation.

## Action poses: joint angles

For throws, falls and fights, limbs are set by angles instead of named poses. Angles are in degrees,
measured from straight down, positive toward the direction the character faces.

- Arm: shoulder at (±(sw-7), 96 - shrug). Upper arm 70 long (76 on the forward axis), forearm 64 (70 forward).
- Leg: hip at (±20.8, 214). Thigh 116 long (126 forward), shin 94 (104 forward). Third value is the foot angle.
- The forward axis is stretched because the side-on body is narrowed by `bw = 0.84`.
- Poses are authored facing left. Facing right mirrors x, negates rot, tt, ht and foot angle, and swaps the arms and legs.
- A key pose is: hip position on screen (X, Y), `rot`, `tt`, `ht`, `shrug`, two arms (upper, fore),
  two legs (thigh, shin, foot), two hand shapes.
- Easing between keys: `io` smoothstep, `in` x², `out` 1-(1-x)², `lin`, `over` = 1 + 2.2(x-1)³ + 1.2(x-1)² (overshoot).
  Hand shapes switch 35% of the way into a segment.
- A grip is held by forward kinematics: while the bouncer has the collar, his X is solved each frame so his
  far hand lands on the patron's collar point (14, 86).

Scales in the test: patron 0.59, bouncer 0.62. Ground y = 668. Standing hip Y = ground - 226 × scale.

### Patron key poses (facing left unless noted)

| Pose | rot | tt | ht | arms (upper, fore) | legs (thigh, shin, foot) | Y |
|---|---|---|---|---|---|---|
| Marched, on toes | -11 | -8 | 0 | flailing around (110, 150) and (80, 130) | walk cycle ±26 | standing - 3 |
| Pulled back (wind-up) | 9 | 6 | 10 | (140, 170), (120, 160) | (22, 6, 0), (10, -6, 0) | standing |
| Launched | -48 | -6 | 0 | (118, 128), (104, 118) | (-18, -52, 20), (-40, -74, 30) | standing - 30 |
| In flight | -78 | 0 | 0 | (150, 162), (140, 156) | (-8, -24, 20), (-24, -46, 30) | ground - 150 |
| Impact | -90 | 0 | -10 | (166, 176), (156, 170) | (6, -10, 10), (12, -70, 20) | ground - 15 |
| Prone | -90 | 0 | 6 | (168, 176), (158, 170) | (4, -4, 0), (8, -8, 0) | ground - 15 |
| Hands and knees | -78 | 0 | -18 | (92, 88), (96, 92) | (96, 6, 0), (88, 2, 0) | ground - 80 |
| One knee | -24 | -6 | -4 | (70, 95), (20, 40) | (108, 24, 24), (24, -64, 0) | ground - 80 |
| Standing | 0 | -3 | 0 | (8, 18), (-6, 10) | default | standing |
| Rage, fists up (facing right) | 0 | -8 | 0 | (46, 140), (36, 132) | (16, 2, 0), (-14, -22, 0) | standing |
| Haymaker wind-up | 0 | 16 | 0 | (52, 128), (-52, 84) | (20, 6, 0), (-16, -26, 0) | standing |
| Haymaker swing | 0 | -26 | 0 | (30, 100), (104, 98) | (34, 6, 0), (-30, -48, 20) | standing + 2 |
| Hit | 12 | 22 | 34 | (96, 60), (120, 90) | (30, 20, 0), (-4, -10, 0) | standing - 4 |
| Stagger | 22 | 10 | 20 | (130, 150), (150, 170) | (40, 26, 0), (10, -6, 0) | standing + 4 |
| Sitting | 10 | 8 | -10 | (-44, -22), (-36, -14) | (84, 82, 82), (112, 28, 0) | ground - 15 |

Timing (seconds): march 0.8 to 2.1, wind-up to 2.5, launch 2.75, flight 3.02, impact 3.25, settle 3.65,
hold to 4.7, hands and knees 5.2, one knee 5.75, standing 6.3, turn 6.4, rage 6.9, wind-up 7.3, swing 7.5,
overextended 7.9, hit 8.14, stagger 8.6, sitting 8.95.

### Bouncer key poses (always facing left)

| Pose | tt | ht | arms (upper, fore) | legs (thigh, shin, foot) |
|---|---|---|---|---|
| Grip, walking | -7 | 0 | (48, 78), (84, 100) | walk cycle ±20 |
| Wind-up | 10 | 0 | (14, 84), (34, 112) | (-10, -18, 0), (12, 2, 0) |
| Heave | -24 | 0 | (84, 86), (98, 96) | (38, 6, 0), (-30, -48, 22) |
| Dusting hands | 0 | 0 | (46, 128), (60, 112), alternating ±14 | default |
| Guard | 6 | 0 | (44, 150), (52, 142) | (18, 4, 0), (-14, -22, 0) |
| Lean-back dodge | 22 | 10 | (40, 150), (40, 146) | (8, -2, 0), (-22, -30, 0) |
| Punch wind-up | 12 | 0 | (46, 150), (-56, 96) | (14, 2, 0), (-18, -26, 0) |
| Punch | -18 | 0 | (40, 140), (96, 94) | (34, 6, 0), (-28, -46, 20) |
| Final stance | 0 | 0 | (12, 26), (-8, 14), fists | default |

Timing: grip 0.7 to 2.1, wind-up 2.5, heave 2.75, follow-through 3.2, standing 3.8, dusting 4.0 to 4.9,
standing 5.4 to 6.5, guard 6.95, dodge 7.5, wind-up 7.85, punch 8.0, hold 8.35, standing 9.0,
shaking out hand 9.4 to 10.3, final stance 10.9.

Effects on the beats: speed lines in flight; a burst, dust puffs and a 4-frame screen shake on impact
(-5, 4, -3, 2 px) and on the punch (4, -4, 3, -2 px); a swing arc on the miss; three stars circling the head when sitting.

## Idle motion used in the door test

- Breathing: shoulders ±1.2 on a 3.2 s cycle.
- Weight shift: torso tilt ±1.3 degrees on a 4.6 s cycle.
- Blink: eyelid fully down for 0.13 s.
- Talking: mouth alternates between open and the resting shape every two frames at 12 fps.
- A reaction "jolt": `exp(-5t) * cos(22t)` added to shrug, torso tilt and head tilt.

## Cast used in the mock-ups

| Key | Who | Look |
|---|---|---|
| kid | Tyler M., 19, using his brother's ID | red cap, red hoodie, beard, baggy trousers |
| exec | Cassandra "Cass" V. | black blazer, hair in a bun, clutch |
| drunk | Marcus W. | cream shirt, red tie, messy hair |
| reg | Daniel O. | mustard jacket, red beanie, beard, glasses |
| deal | Petra N. | cream trench coat, blonde slick hair, phone |
| night | Renee A. | red dress, long hair, mustard bag |
| tender | bartender | black vest |
| you | the bouncer | broad build, black tee |
