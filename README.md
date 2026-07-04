# 🌸 Blooming Love

A gesture-controlled romantic web experience — pinch your fingers together and pull them apart to make flowers rise, then spread your fingers to make them bloom, complete with soft music, sparkles, and floating hearts.

Runs entirely in the browser using your webcam. No installs, no downloads — just open the link.

## How It Works

1. **Pinch** your thumb and index finger together, then **pull them apart** — flowers rise from the ground as your fingers spread.
2. Once fully risen, **spread your middle, ring, and pinky fingers** (open palm) to trigger the bloom.
3. Petals unfurl, soft music plays, sparkles burst, and hearts float upward.
4. Lower your hand to reset and try again.

## Tech Stack

- **MediaPipe Tasks Vision** (`@mediapipe/tasks-vision`) — real-time hand landmark tracking, runs via WebAssembly in-browser
- **HTML5 Canvas** — all flower, particle, and heart rendering
- **Vanilla JavaScript** — gesture detection, state machine, animation loop
- **Web Audio (`<audio>`)** — bloom sound trigger

No frameworks, no build step, no backend.

## Running Locally

Camera access requires a server (won't work opening the file directly):

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Files

- `index.html` — everything: markup, styles, and logic
- `bloom.mp3` — sound effect played when the flower blooms (must sit in the same folder)

## Deployment

Deployed as a static site — works on Vercel, Netlify, or GitHub Pages. HTTPS is required for camera access in production (all three platforms provide this automatically).

## Browser Notes

- Requires camera permission
- Tap the "Tap to begin 🌸" overlay first — this unlocks audio playback (browsers block autoplay until a user interaction occurs)
- Works best in good lighting with one hand clearly visible in frame

## Tuning Gesture Sensitivity

If detection feels too sensitive or not sensitive enough, adjust these constants near the top of `index.html`:

```javascript
const PINCH_CLOSE = 0.04;   // distance when thumb+index are pinched
const PINCH_FAR = 0.22;     // distance when fully pulled apart
const BLOOM_OPEN_THRESHOLD = 0.16;  // finger spread needed to trigger bloom
const BLOOM_HOLD_REQUIRED = 5;      // consecutive frames needed to confirm bloom gesture
```

Watch the on-screen debug readout (top-left) while testing to see live values and calibrate these to your hand and camera setup.

## Credits

Built as a computer vision experiment combining hand-gesture recognition with generative visuals for a personal, romantic touch.
