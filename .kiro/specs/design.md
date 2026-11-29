# System Architecture & Technical Design: Kiroween Chronos

## 1. Zero-Dependency Core Architecture
Kiroween Chronos is engineered using pure, framework-free Web Standards (HTML5, CSS3, ES6+ JavaScript) to guarantee sub-50ms load times, zero bundle bloat, and 100% offline reliability via a custom Service Worker (`sw.js`).

## 2. Sub-Systems & Engines
- **Natural Language & Voice Parser (`script.js`):** Uses the Web Speech API (`SpeechRecognition`) paired with regex-based tokenizers to extract task titles, durations (e.g., `15m`), urgency flags (`!doom`), and workspace tags (`#coding`).
- **Procedural Web Audio Synthesizer:** Generates real-time harmonic feedback (task completion chimes, level-up fanfares, ritual ticks) using `AudioContext` oscillators and gain envelopes—eliminating external `.mp3`/`.wav` assets.
- **HTML5 Canvas Particle Physics Engine:** Renders 60fps celebratory particle explosions upon XP gain and rank-ups using `requestAnimationFrame` with velocity, gravity, and alpha-decay vectors.
- **Gamified XP & Velocity Heatmap:** Stores persistent state in `localStorage` with JSON export/import capabilities, computing 7-day rolling consistency streaks and dynamic rank thresholds.
