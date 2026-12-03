# Side-Eye Swarm 😒

Thousands of glowing particles you control with your hands, using nothing but a laptop webcam.
Point, pinch, make a fist, or sign letters, and the swarm reacts in real time.
Everything runs in your browser: no extra hardware, and your video never leaves your computer.

**🔗 Try it live:** https://brandozerd.github.io/side-eye-swarm/handswarm.html
*(use Chrome for the best results, and allow the camera)*

![Hand Mirror demo](images/mirror.gif)

## ✨ What it does

| Mode | Key | What happens |
|---|---|---|
| ☁️ Cloud | `1` | The swarm follows your index finger like a glowing cloud |
| ⚫ Condensed | `2` | The swarm squeezes into a tight ball |
| 🔤 Word | `3` | Type anything and the swarm spells it |
| ✋ Hand Mirror | `4` | The swarm becomes a particle copy of your hands |
| 🤟 ASL | `5` | Hold an ASL fingerspelling letter and the swarm spells what you sign |

### Hand gestures
- **Pinch** (thumb + index): squeezes the cloud, or **explodes** your particle hand in mirror mode 💥
- **Fist ✊** (hold): condenses the swarm
- **Open palm 🖐️**: spreads it back out
- **Thumbs-up 👍** (hold): switches to the next mode
- **Point ☝️** (mirror mode, two hands): particles slowly **stream** from one hand to the other 🌊

Press `L` to switch layouts (split screen, swarm only, webcam only), and drag the white bar to resize.

![Split screen](images/split.png)

## 💡 Why I made it
✏️ The microbots in *Big Hero 6* stuck with me: tiny robots that move as one and build whatever
their controller imagines. I wanted to see how close I could get with just a webcam and a browser.
The long-term goal is to control the swarm with your eyes, which is where the name comes from.

## 🛠️ Tech stack
- **HTML + JavaScript**: no frameworks
- **HTML Canvas**: drawing thousands of particles at 60 fps
- **[MediaPipe Hand Landmarker](https://developers.google.com/mediapipe)** (Google): finds 21 points on each hand from the webcam
- **GitHub Pages**: hosting
- **GitHub Codespaces**: where I coded it

## ⚙️ How it works
- **Swarm physics:** every particle is pulled toward a target, slowed by friction, nudged by a
  little randomness, and capped at a max speed. Changing the *target* is how every mode works.
- **Hand tracking:** MediaPipe gives 21 points per hand. I store them as 0–1 fractions, so the
  same hand can be drawn in any panel size.
- **Calibration:** points are **smoothed** so they don't jitter, lost hands get a 300 ms
  **grace period** instead of vanishing, and pinches use **two thresholds** (start below 0.25,
  end above 0.35) so they don't flicker.
- **Pinch detection** divides the thumb–index distance by hand size, so it works near or far from the camera.
- **Hand Mirror:** each particle is assigned one of the hand's 21 "bones" and a spot along it,
  then flies to `start + (end - start) * f` every frame.
- **ASL:** my hand shape becomes 63 numbers (relative to the wrist, scaled by hand size), and a
  **k-nearest-neighbors** classifier compares it with letters I recorded in `asl.html`.

## 🐛 Problems I ran into
✏️ (edit these to match what you remember)
- **The whole screen turned cyan:** I misspelled `fillStyle` as `fillStiyle`. JavaScript didn't
  error; it just silently kept the last color.
- **The camera froze on "asking for camera" in Safari:** Safari won't play a video hidden with
  `display:none`, so I hid it as a 1-pixel invisible video instead.
- **The page crashed in mirror mode:** I used `mirrorOn` before the line that created it.
  In JavaScript, order matters.
- **Pinches flickered on and off:** fixed with smoothing and the two-threshold (hysteresis) trick.

## 🚀 Run it yourself
No installs needed, just Python (for a tiny local server) and a webcam.

1. Clone the repo
```sh
git clone https://github.com/Brandozerd/side-eye-swarm && cd side-eye-swarm
```

2. Start a local server
```sh
python -m http.server 8000
```

3. Open `http://localhost:8000/handswarm.html` in Chrome and allow the camera

4. *(Optional, for ASL mode)* open `http://localhost:8000/asl.html`, hold a letter sign, and press
   that letter's key about 30 times to record it. Then go back to `handswarm.html` and press `5`.

### Files
| File | What it is |
|---|---|
| `handswarm.html` | The main project: swarm + hands + gestures + ASL |
| `hands.html` | Hand-tracking test lab (split screen, pinch tuning) |
| `asl.html` | Record ASL letters and test the classifier |
| `index.html` | The original mouse-only swarm |

## 🔮 What's next
- 👀 **Eye tracking:** control the swarm by looking (the "Side-Eye" part!)
- 🌐 **3D hologram mode** with head tracking
- 🤟 Testing ASL accuracy honestly on other people's hands, and adding J and Z (moving letters)

## 🤖 AI disclosure
I used Claude (an AI assistant) throughout this project:
- **As a tutor:** explaining concepts like vectors, easing, normalization and kNN, and quizzing me.
- **For debugging:** finding typos, misplaced brackets and ordering bugs.
- **For code:** Claude wrote large parts of the later features (split screen, gestures, the ASL
  integration and parts of Hand Mirror). I reviewed, tested and tuned them, and typed the earlier
  versions myself.
- **For this README:** Claude helped draft it, and I edited it to match my project.

✏️ (adjust this section so it's exactly true)

## 🙏 Credits
- Hand tracking by [MediaPipe](https://developers.google.com/mediapipe) (Google)
- Inspired by the microbots in *Big Hero 6*. This is an original project, not affiliated with Disney.
