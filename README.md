# Finger Draw

A real-time hand-tracking drawing app powered by MediaPipe. Move your fingers in the air to paint on screen via webcam. Each finger has its own color, both hands work independently, and you can toggle any finger on/off. No mouse, no touch — just your hands.

## How to Run

```bash
node server.js
```

Open `http://localhost:8088` in your browser. Allow camera access when prompted.

## Requirements

- Node.js
- A modern browser with WebGL support (Chrome/Edge recommended)
- A webcam

## Notes

- On Windows Chrome, GPU delegate may cause model loading to hang. The app uses CPU delegate by default.
