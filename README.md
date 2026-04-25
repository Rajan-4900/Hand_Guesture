<!-- Icon-based README — clean, visual, and ready for GitHub -->
# ✨ QUANTUM — Particle Orchestra

> A hand-controlled, shader-driven particle demo — wave, pinch, amaze.

🎯 Highlights
- ✨ GPU-accelerated particle system (50,000 particles default)
- 🖐️ Gesture controls via MediaPipe Hands (rotate + pinch-to-expand)
- 🔢 9 preset shapes (press keys 1 → 9)

🚀 Quick Start
1. Serve the folder (camera access requires HTTP):

```powershell
python -m http.server 8000
```

2. Open in Chrome: `http://localhost:8000/Three.html`

🎮 Controls
- 1️⃣–9️⃣ : change visual shape
- 🖐️ Move your hand: rotate the particle cloud
- 🤏 Pinch (thumb + index): expand/contract the system

⚙️ Tips & Troubleshooting
- ⚡ Performance: reduce `count` in `Three.html` for slower devices
- 🔒 Camera: ensure permission granted and page served over `http(s)`
- 🌐 CDN issues: replace CDN script tags with local copies if offline

📁 Files
- [Three.html](Three.html) — complete demo (renderer, shaders, webcam input)

💡 Ideas to Level Up
- 🛠️ Add an on-page UI for particle count, color palettes, and shader sliders
- 🎞️ Add a record/clip button for quick GIF export
- 🔁 Fallback animation for no-camera mode

🙏 Credits
- Built with `three.js` and MediaPipe Hands (CDN-loaded)

📝 License
- Free to use for demos, portfolio pieces, and experimentation.

📌 Enjoy — wave, pinch, create.
