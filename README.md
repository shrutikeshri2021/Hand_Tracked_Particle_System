# Hand-Tracked Particle System
https://hand-tracked-particle-system.onrender.com
## What It Is

An interactive real-time particle visualization system that responds to your hand gestures. Control thousands of glowing particles that morph into different 3D shapes as you move your hands in front of your camera.

## How to Play

1. **Open the file** `particle-system-pro.html` in your web browser
2. **Allow camera access** when prompted
3. **Make gestures** to interact:
   - **✊ Fist** → Automatically cycles through 8 shapes (Sphere, Spiral, Torus, Heart, Cube, Pyramid, Galaxy, DNA)
   - **✋ Open Hand** → Particles repel away from your hand
   - **🤌 Pinch** → Zoom in and out with your thumb and index finger
4. **Adjust physics** with the sliders on the right to change particle behavior
5. **Toggle effects** like trails, sound, and background music

That's it! Move your hands and watch the particles dance.

## What It's Using

- **Three.js (r128)** - 3D graphics library for rendering 6000+ particles with GPU acceleration
- **MediaPipe Hands** - Google's real-time hand detection tracking 21 landmarks per hand at 30-50 FPS
- **Web Audio API** - Sound synthesis for gesture effects and ambient background music
- **Canvas/WebGL** - GPU-accelerated rendering for smooth performance
- **HTML5 Video** - Webcam access and camera feed display
- **JavaScript ES6** - Core logic, physics simulation, and gesture recognition

## Features

- 8 dynamic 3D shapes that particles morph into
- Physics simulation with adjustable friction, repulsion, attraction, and gravity
- Particle trail effects for motion visualization
- Fist gesture detection for automatic shape cycling
- Hand gesture recognition (pinch zoom, open hand repel)
- Real-time FPS and hand tracking statistics
- Sound effects and background ambient music
- Screenshot capture functionality
- Responsive to window resizing
- Runs entirely in your browser (no installation needed)
