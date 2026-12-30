# Decisions

## Decided

**Build**
- Start fresh on the current Expo SDK in a new branch and port logic; do not upgrade the old app in place.
- The Anthropic API key never ships in the app. Calls go through a Supabase edge function with a passcode and a daily cap.
- Review happens on an iPhone through Expo Go.

**Art**
- Style is "Pulp Print": two inks (red, black) on cream paper with a mustard spot colour and halftone dots.
- Characters are drawn from data (build, height, hair, headwear, facial hair, top, bottom, pose, prop), so the
  written description and the drawing always agree.
- Heads have three views: front, three-quarter, profile.
- Floors and large fields are flat colour. Dots are for shadow only.
- A grin is a small mouth with a thin band of teeth. Blocky clenched teeth are reserved for one expression, "exasperated". Anger is a toothless snarl.
- Hands scale with arm thickness. The fist has a knuckle row, finger lines and the thumb across the front.
- Animation is puppet-style: parts move between key poses set by joint angles, with wind-up and follow-through.
  Graphics are procedural; big actions (throw, fall, punch, get up) are authored as key-pose sequences and varied by the game.

**Inside view**
- Main view is the bar seen from the street through the front window (New York block: brick, fire escape, neon BAR sign, striped awning, cab).
- A round lens (from the peephole option) is the way to zoom in on a table.
- Rejected: corkboard.

**Hook**
- A case file about the player after each shift: "a read on tonight's choices, not a diagnosis".
- Everyone works the same nightly queue.
- Each shift ends as a shareable paperback cover.

**Conversation**
- Patrons can talk to each other, interrupt, and react without being asked.
- The player chooses who a question goes to (one person or everyone) and can separate people.
- Named disorders are not put on patrons. The case file is never a diagnosis.

## Proposed, not yet confirmed by Mark

- **"That doesn't match" button.** No automatic contradiction stamp. The player calls it: a right call cracks
  the patron and counts in the case file; a wrong call offends the patron and unsettles the queue; a missed
  contradiction shows up in the case file afterwards. Mocked up in `videos/that-doesnt-match.mp4`.
  Open points: whether patrons give a small tell before the call, what a wrong call costs, whether the
  counters show during play or only in the case file.
- Patron personality as hidden trait dials on five domains (negative affectivity, detachment, antagonism,
  disinhibition, psychoticism), plus observable intoxication signs as tells. Parked.

## Known weak spots in the prototype

- A body on the ground is posed from the standing rig; a crumple needs its own key poses.
- A character turning around flips in one frame.
- Folded arms do not read in side view.
- The fight is cramped near the door; the app needs a camera shift or more sidewalk.
- In the street view a fight mid-room is small; trouble should come forward or trigger the lens.
- None of this has run on a phone yet. Skia holding about ten animated figures at full frame rate in Expo Go is untested.

## Standing gameplay requirements (from the first playtest)

Full-body characters that match their description. Never reveal a fake ID before the decision.
A play button for patron speech, no auto-speak. Short patron openers. A visible ID card the player can
question field by field. Quit bottom-left, pause bottom-right. An inside view available at any time.
Patrons speak only when asked. Typed text visible in the input box. Fast, with a strong hook.
Conversations never feel the same. Bouncer personality emerges from play. Patron-initiated bribes.
A no-ID scenario. A three-phase fight.
