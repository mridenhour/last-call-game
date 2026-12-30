# Last Call

A single-player mobile bouncer sim. The player works the door of a bar, questions patrons in free
conversation, checks IDs, and decides who gets in. Built with React Native and Expo, shared with
friends through Expo Go. The owner, Mark, reviews on an iPhone.

## Where things stand

- `main`: the original trivia-style game on Expo SDK 54. It no longer runs in current Expo Go.
- `ai-upgrade` (PR #1): added AI patron conversations. Its patron calls use a retired model ID
  (`claude-sonnet-4-20250514`), so they fail. Treat this branch as a source of logic to port, not a base.
- `art-prototype/`: the agreed art direction and interaction design. **Read these before building anything:**
  - `art-prototype/DECISIONS.md`: what is decided, what is proposed, known weak spots, playtest requirements.
  - `art-prototype/RIG-SPEC.md`: the character rig as numbers (palette, proportions, poses, faces, keyframes).
  - `art-prototype/BUILD-PLAN.md`: the order of work for the rebuild.
  - `art-prototype/videos/`: motion tests showing the target look and feel.

The app has not been rebuilt yet. The next job is step 1 of `BUILD-PLAN.md`.

## Rules for this project

- The Anthropic API key never ships in the app or the repo. Model calls go through a Supabase edge
  function with a passcode and a daily cap.
- Never reveal a patron's hidden truth (fake ID, real age) in the UI before the player decides.
- The case file about the player is "a read on tonight's choices, not a diagnosis". No named disorders on patrons.
- Appearance is data. A patron's written description and drawing come from the same record.
- ID facts have one source of truth, and code (not the model) computes the correct call.
- Art is drawn procedurally with `@shopify/react-native-skia`. Do not add image sprites for characters.
- Anything that needs a custom native build (for example `expo-speech-recognition`) is out of scope
  while the game is shared through Expo Go. Use keyboard dictation for voice.
- Mark is new to mobile development. Explain commands he needs to run, and check that the app actually
  runs on a phone before calling a step done.
- Before relying on a version, model ID or API detail, check the current documentation. Details in
  these notes were correct in late 2026 and may have moved.
- Commit only when asked. Work on a branch, never directly on `main`.
