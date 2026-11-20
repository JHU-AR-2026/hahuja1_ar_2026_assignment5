# AR Assignment 5

Harsh Ahuja (hahuja1), Intro to AR, Fall 2026

## Contents

- Q2a: the base robot model (`robot_q2a.obj`, `robot_q2a.mtl`)
- Q2b: the colored robot (`robot_q2b.obj`, `robot_q2b.mtl`)
- Q2c: the robot with Happy and Surprised shape keys (`robot_q2c.glb`) and a recording of each expression
- Q2d: the rigged robot with a walk cycle (`robot_q2d.glb`), a recording of the walk, and the Blender file `robot.blend`
- Q3: a Babylon.js WebXR scene (`q3_robot_ar.html`) that places the robot in AR and plays its animations

## How to run Q3

The page loads the model from `assets/`, so it needs a local server. Opening the HTML file directly won't load the robot.

```
cd Q3
python3 -m http.server 8765
```

Then open http://localhost:8765/q3_robot_ar.html in Chrome.

On a Quest, or in Chrome with the Immersive Web Emulator extension, click the AR button in the bottom right to enter AR. Controls:

- Right trigger: place the robot on the surface you are pointing at (or on the floor in front of you if no surface has been found yet)
- A: walk, press again to pause
- B: happy expression
- X: surprised expression
- Y: cycle through the three animations
- Left thumbstick: turn the robot

Without an AR device the page shows a desktop preview. Keys 1, 2 and 3 play Walk, Happy and Surprised, and space cycles through them.
