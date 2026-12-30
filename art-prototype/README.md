# Last Call: art and interaction prototype

This folder records the art direction and interaction decisions made before the app rebuild.
It holds the motion tests as video and the numbers needed to rebuild the character rig in the app.

The still mock-ups live on a design canvas ("Last Call Art Directions"), not in this repo:
https://claude.ai/artifact/85sS1Szrrh5XPwfdN6Pe8Q (private to Mark).

## What is and is not here

- `videos/`: six motion tests, 12 frames a second, phone-sized (390 x 844 logical).
- `DECISIONS.md`: what was decided, what is still open.
- `RIG-SPEC.md`: palette, proportions, pose tables, face presets and keyframes for the character rig.

The Python scripts that drew these were prototypes written in a temporary cloud workspace.
That workspace was cleared before they were committed, so **the scripts are not in this repo**.
Their full text is still in the chat history that produced them, and `RIG-SPEC.md` carries the
values that matter for the port. The app will redraw the rig in TypeScript with Skia; it is not
meant to run the Python.

## Videos

| File | Length | Shows |
|---|---|---|
| `door-motion.mp4` | 9.5 s | One patron at the door: waiting, nervous, caught |
| `street-motion.mp4` | 10 s | Bar seen through the front window; cab passes; a fight starts inside |
| `throw-out-v1.mp4` | 10 s | First throw-out attempt (superseded) |
| `throw-out-and-fight.mp4` | 13 s | March, heave, landing, getting up, missed swing, punch, sit-down |
| `group-conversation.mp4` | 16 s | Three friends at the door; one answers for another; separating them |
| `that-doesnt-match.mp4` | 18 s | The "That doesn't match" button: one right call, one wrong call |

Some videos were re-rendered several times with small art fixes (smaller grin, redrawn fists).
The copies here are the ones that could be recovered and may not all be the final render.
