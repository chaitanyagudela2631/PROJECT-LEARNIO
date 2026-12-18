# PROJECT LEARNIO

Kids learn all **26 English letters** by writing them in the air in front of a webcam. LEARNIO asks for a random letter, watches the child's fingertip, and when the drawn shape matches it says the letter out loud ("Ay for Apple!") with a chime and a star.

Everything runs in the browser. No video is recorded, uploaded or stored.

## Run it

1. Open `index.html` in Chrome or Edge (internet needed the first time to load the hand-tracking library and fonts).
2. Press **Start camera** and allow camera access.
3. Hold up one finger and trace the letter shown. Keep the sound on.

If the camera will not start from a double-clicked file, serve the folder instead:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Camera access needs `https://` or `localhost` once hosted (GitHub Pages and Netlify are fine).

## How to play

- A random letter is chosen (no repeats until you have learned all 26).
- **Point with one finger** to draw. **Fold the finger down** to lift the pen between strokes (the bar of an A, the arms of an H).
- When you lower your hand, or wait 2 seconds, the letter is checked automatically. **Check my letter** does it right away.
- Correct: chime, the letter name is spoken, plus a picture word (A is for Apple). Wrong: a gentle retry, and after two misses the dashed **guide** switches on.
- The speaker button replays the letter. **Skip** swaps the letter for another one.

## How it works

1. `getUserMedia` gives a live webcam stream (nothing saved).
2. [MediaPipe HandLandmarker](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) finds 21 hand points per frame, on-device.
3. The index fingertip builds one or more strokes; a folded finger ends a stroke.
4. The strokes are matched against templates for A-Z using the **$P point-cloud recognizer** (Vatavu, Anthony & Wobbrock, 2012), which works for multi-stroke shapes and ignores stroke order and direction.
5. The letter is spoken with the browser's built-in speech synthesis.

## Honest limits

- **Uppercase letters only.**
- Tested here with a simulated hand (all 26 letters pass; sloppy drawings are about 80-90% accepted in simulation), **not yet with real children**. Look-alike pairs (D/O, B/S, P/R, H/N) are the most likely to be confused, so the app accepts a near-tie for the asked letter.
- Spoken voices depend on your browser and operating system; very old browsers may be silent.
- Needs decent light and a hand roughly an arm's length from the camera.

## Roadmap

- [ ] Test with real children and tune the thresholds
- [ ] Lowercase letters and numbers
- [ ] Phonics sounds ("ah, buh, kuh") as well as letter names
- [ ] Save progress per child on the device

## License

MIT, see [LICENSE](LICENSE).
