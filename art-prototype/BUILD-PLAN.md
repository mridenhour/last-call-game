# Build plan

The order is chosen so the riskiest unknown is tested first: nothing in the art has run on a phone yet.

## 1. Fresh app and a moving character on the phone

- New branch from `main`. Remove the old game screens; keep nothing that is not ported on purpose.
- Upgrade to the Expo SDK that current Expo Go supports (SDK 58 when this was written; confirm).
- Add `@shopify/react-native-skia` and confirm it runs in Expo Go on an iPhone.
- Port the rig from `RIG-SPEC.md`: one character, front view, standing, with the idle motion
  (breathing, blink, weight shift) and the paper, ink and halftone treatment.
- Build a gallery screen that cycles characters, views, expressions and poses.

**Done when:** Mark opens the gallery in Expo Go and one character is breathing and blinking smoothly.
This answers whether Skia holds the style at full frame rate. If it does not, stop and rethink before going on.

## 2. The full rig

- Three head views, all hands, named arm poses, expression dials, garments, hair and headwear.
- Joint-angle action poses and the keyframe player (easing, grip solved by forward kinematics).
- Rebuild the throw-out and fight from the key poses in `RIG-SPEC.md` and compare with
  `videos/throw-out-and-fight.mp4`.
- Fix the known weak spots while porting: a real crumple on the ground, a turn-around that takes
  more than one frame, folded arms in side view.

Some shapes are marked "not recorded" in `RIG-SPEC.md` (hair, hats, beards, clothing, six face presets).
Redraw them to match the videos and the design canvas.

## 3. The door

- Door scene with wall, lamp and height ruler; HUD (door and inside tabs, till, heat); capacity bar.
- The ID card the player can question field by field.
- Patron data model: appearance, ID facts, hidden truth, with code computing the correct call.
- Quit bottom-left, pause bottom-right. Typed text visible in the input box.

## 4. The conversation engine

- Supabase edge function proxy: passcode, daily cap, key stored as a secret.
- Structured replies from the model: line, nervousness, cooperation, bribe offer, tell slipped,
  face and pose dials. The face and pose dials drive the rig.
- Streaming, and the next patron generated while the current one is at the door.
- A small fast model for turns and a larger one for generating patrons (confirm current model IDs).
- Patrons speak only when asked. No silence timer. A play button for speech, no auto-speak.
- Groups: several patrons in one exchange, choosing who a question goes to, separating people.
- Port from `ai-upgrade` where it helps: bouncer personality, bribe detection, fight phases.

## 5. Inside view

- The bar seen from the street through the front window, with patrons at three depths.
- The lens to zoom in on a table.
- Trouble comes forward or triggers the lens, so a fight is never too small to notice.

## 6. The hook

- Case file after the shift, built from what the player did.
- The paperback cover share card.
- The same nightly queue for everyone.
- The "That doesn't match" button, once Mark confirms the open points in `DECISIONS.md`.

## Open decisions for Mark

- Confirm or change the "That doesn't match" mechanic, including what a wrong call costs.
- Whether the right-call and wrong-call counters show during play or only in the case file.
- Whether to add the patron trait dials now or later.
