# ASLTrainStudio

**ASLTrainStudio** is a browser-based American Sign Language (ASL) recognition app that translates hand signs into text in real time. It uses MediaPipe Hands for hand landmark detection and a lightweight centroid-based classifier — no server or GPU required.

---

## Features

### Real-Time ASL Detection
- Webcam-based hand tracking using [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html)
- 45-dimensional feature vector extraction from 21 hand landmarks
- Weighted centroid distance classifier with Gaussian kernel scoring
- Live confidence bars showing top predictions

### Built-in Signs (10)
Hello, Thank You, Yes, No, Please, Sorry, Help, I Love You, Good, Stop

### Sign Studio — Custom Sign Training
- Train brand-new custom signs by recording hand samples directly in the browser
- Calibrate existing built-in signs to improve accuracy for your hand shape, angle, and lighting
- Live camera preview inside the training modal with a REC indicator
- Minimum 10 samples required per sign; 30+ recommended for best accuracy

### Live Transcript
- Recognized signs appear as a running transcript
- Copy to clipboard with visual confirmation
- Clear transcript on demand

### Detection Modes
- **Top Prediction** — always accepts the highest-scoring sign (faster, may pick up noise)
- **55% Threshold** — only accepts signs above 55% confidence (stricter, more accurate)

### Export / Import
- Export custom signs and calibration data as JSON
- Import previously saved training data to continue where you left off
- Data format version 3 with backward-incompatibility checks

### Demo Mode
- Simulates sign detection without a camera
- Click sign chips in the sidebar to add them to the transcript

---

## Tech Stack

| Layer | Technology |
|---|---|
| Hand Tracking | [MediaPipe Hands v0.4](https://google.github.io/mediapipe/solutions/hands.html) |
| Classification | Pure JS centroid-based classifier (no TensorFlow dependency) |
| Frontend | Vanilla HTML/CSS/JS (single file) |
| Fonts | [DM Sans](https://fonts.google.com/specimen/DM+Sans), [Playfair Display](https://fonts.google.com/specimen/Playfair+Display) |
| Speech | Web Speech API (SpeechSynthesis) |

---

## Getting Started

### Prerequisites
- A modern browser (Chrome, Edge, or Firefox recommended)
- A webcam

### Running Locally

Since browsers block webcam access on `file://` URLs, you need to serve the file over HTTP:

```bash
# Using Python
python3 -m http.server 8000

# Using Node.js
npx serve .
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

### Usage

1. Click **Start Camera** to enable webcam and hand tracking
2. Show ASL signs to the camera — detected signs appear in the live transcript
3. Use **Train Sign** to open Sign Studio and teach new signs or calibrate existing ones
4. Use **Copy** to copy the transcript, or **Clear** to reset it
5. Click **Stop** to turn off the camera; click **Start Camera** to restart

---

## Architecture

```
Webcam → MediaPipe Hands → 21 Landmarks → Feature Extraction (45-dim) → Centroid Classifier → Transcript
```

### Feature Vector (45 dimensions)
- Fingertip-to-wrist distances (5)
- Fingertip-to-palm-center distances (5)
- Finger curl angles at PIP joints (5)
- Finger extension ratios (5)
- Inter-fingertip distances (10)
- Thumb-to-finger distances (4)
- Hand orientation features (3)
- Finger spread angles (4)

### Classification
The classifier computes a weighted Euclidean distance between the input feature vector and each sign's centroid, then applies a Gaussian kernel to produce probability scores. Custom signs and calibration samples are blended using nearest-neighbor matching.

---

## Project Structure

```
ASLTrainStudio/
└── index.html    # Single-file app (HTML + CSS + JS)
```

---

## Customization

### Adding Built-in Signs
1. Define a new centroid vector in the `SIGN_CENTROIDS` object
2. Add the sign name to the `SIGNS` array
3. Add sign metadata (emoji, hint) in the `rebuildPhraseGrid()` function

### Adjusting Detection Sensitivity
Modify the `DETECTION_PRESETS` object to change confidence thresholds and cooldown timers.

### Adjusting Feature Weights
Edit the `FEATURE_WEIGHTS` array to emphasize or de-emphasize specific feature groups (e.g., curl angles vs. orientation).

---

## References

- Google. (2023). *MediaPipe Hands: On-device real-time hand tracking*. https://google.github.io/mediapipe/solutions/hands.html
- Lugaresi, C., Tang, J., Nash, H., McClanahan, C., Uboweja, E., Hays, M., ... & Grundmann, M. (2019). MediaPipe: A framework for building perception pipelines. *arXiv preprint arXiv:1906.08172*. https://arxiv.org/abs/1906.08172
- Zhang, F., Bazarevsky, V., Vakunov, A., Tkachenka, A., Sung, G., Chang, C. L., & Grundmann, M. (2020). MediaPipe Hands: On-device real-time hand tracking. *arXiv preprint arXiv:2006.10214*. https://arxiv.org/abs/2006.10214

---

## License

This project is open source. Feel free to use, modify, and distribute.
