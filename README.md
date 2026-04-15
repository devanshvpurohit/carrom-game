# 🎯 Carrom — Gesture Edition

A fully-featured **Carrom board game** built in pure JavaScript + HTML5 Canvas, with **MediaPipe hand gesture controls** via webcam.

![Carrom Game](https://img.shields.io/badge/Game-Carrom-gold?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-Pure_JS-yellow?style=for-the-badge&logo=javascript)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-blue?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/Dependencies-Zero-green?style=for-the-badge)

---

## ✨ Features

- **Realistic Physics** — elastic disc-disc collisions with spin, wall dampening, pocket detection
- **Stunning Visuals** — pre-rendered mahogany board, 3D-shaded pieces, wood grain, glint highlights
- **Dual Controls** — Mouse or hand gestures (toggle anytime mid-game)
- **MediaPipe Hands** — real-time hand tracking via webcam
- **Full Game Rules** — Queen cover rule, foul detection, 2-player turn system
- **Particle Effects** — spark collisions, ripple rings, board shake on impact
- **Glassmorphism UI** — frosted-glass score panels, animated power bar, gesture HUD

---

## 🎮 How to Play

### Mouse Controls
| Action | Input |
|--------|-------|
| Move striker | Move mouse along baseline |
| Aim | Point mouse toward target |
| Charge power | Hold mouse button |
| Shoot | Release mouse button |

### ✋ Hand Controls (MediaPipe)
| Action | Gesture |
|--------|---------|
| Move striker | Wrist left/right position |
| Charge power | Pinch (thumb + index finger close) |
| Shoot | Open hand (release pinch) |

---

## 📋 Game Rules

- **Player 1** (White) plays from the **bottom** baseline
- **Player 2** (Black) plays from the **top** baseline
- **Pocket your pieces** to score **+1** each
- **Queen** (♛ red) = **+3 bonus** — but you must cover it with your own piece in the same turn
- **Foul** (striker pocketed) = **−1 point**, turn passes
- **Win** — pocket all your pieces first

---

## 🚀 Running Locally

No build step needed — it's a single HTML file!

```bash
# Clone
git clone https://github.com/YOUR_USERNAME/carrom-game.git
cd carrom-game

# Serve (needed for MediaPipe CDN + camera API)
python3 -m http.server 5050
# then open http://localhost:5050
```

> ⚠️ **Camera access requires HTTPS or localhost** — open via a local server, not directly as a `file://` URL.

---

## 🛠 Tech Stack

| Layer | Tech |
|-------|------|
| Rendering | HTML5 Canvas 2D API |
| Physics | Custom elastic collision engine |
| Gestures | [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands) |
| Fonts | Google Fonts — Outfit |
| Styling | Vanilla CSS (glassmorphism) |
| Framework | **None** — pure JS |

---

## 📁 Project Structure

```
carrom-game/
└── index.html     # Entire game — HTML + CSS + JS in one file
```

---

## 🤝 Contributing

PRs welcome! Ideas for improvement:
- Mobile touch controls
- AI opponent
- Sound effects
- Online multiplayer (WebSockets)

---

## 📄 License

MIT © 2024
