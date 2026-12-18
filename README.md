# PROJECT LEARNIO (React)

Kids learn all **26 English letters** by writing them in the air in front of a webcam. LEARNIO asks for a random letter, tracks the child's fingertip, and when the drawn shape matches it says the letter out loud ("Ay for Apple!") with a chime and a star.

Built with **React 19 + Vite**. All processing happens in the browser: no video is recorded, uploaded or stored.

## Run it

You need [Node.js](https://nodejs.org) 18 or newer and a webcam.

```bash
npm install
npm run dev      # opens http://localhost:5173
```

Allow camera access, press **Start camera**, hold up one finger and trace the letter. Internet is needed (the hand-tracking model and fonts load from a CDN).

```bash
npm run build    # production build in dist/ (deploy to GitHub Pages, Netlify, Vercel...)
npm test         # recognizer checks (plain Node, no framework)
```

Camera access needs `https://` or `localhost`, which every static host above provides.

## How to play

- A random letter is chosen (no repeats until all 26 are learned).
- **Point with one finger** to draw. **Fold the finger down** to lift the pen between strokes (the bar of an A, the arms of an H).
- Lower your hand or wait 2 seconds and the letter is checked automatically (or press **Check my letter**).
- Correct: chime, the letter name is spoken, plus a picture word. Wrong: a gentle retry, and after two misses the dashed **guide** switches on.

## Project structure

```
src/
  App.jsx                    game state (useReducer): deck, stars, learned letters, feedback
  hooks/useAirWriter.js      webcam + MediaPipe hand tracking + stroke capture (frame loop kept in refs)
  lib/recognizer.js          A-Z templates + $P multi-stroke point-cloud recognizer
  lib/sound.js               chime (Web Audio) + spoken letter names (speech synthesis)
  components/                CameraStage, LetterPrompt, ProgressChips, Controls
  styles.css
tests/recognizer.test.js     simulated sloppy drawings, asserts accuracy and false-accept limits
```

## How it works

1. `getUserMedia` gives a live webcam stream (nothing saved).
2. [MediaPipe HandLandmarker](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) finds 21 hand points per frame, on-device.
3. The index fingertip builds one or more strokes; a folded finger ends a stroke. x is flipped so the points match the mirrored preview.
4. Strokes are matched against A-Z templates with the **$P point-cloud recognizer** (Vatavu, Anthony & Wobbrock, 2012): multi-stroke, ignores stroke order and direction. A near-tie for the asked letter is accepted, to be kind to young children.
5. The browser's speech synthesis says the letter.

## Honest limits

- Uppercase letters only.
- Checked with simulated drawings (all 26 pass; sloppy drawings are about 80-90% accepted), **not yet with real children**. Look-alike pairs (D/O, B/S, P/R, H/N) are the most likely to be confused.
- Spoken voices depend on the browser and operating system.
- Needs decent light and a hand about an arm's length from the camera.

## Roadmap

- [ ] Test with real children and tune thresholds in `lib/recognizer.js` (`MAX_D`, `TIE`)
- [ ] Lowercase letters and numbers
- [ ] Phonics sounds ("ah, buh, kuh") as well as letter names
- [ ] Save progress per child on the device

## License

MIT, see [LICENSE](LICENSE).
