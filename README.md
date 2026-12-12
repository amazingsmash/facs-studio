# FACS Studio

Explore facial expressions with 67 animation controls, seven presets and synchronized 2D and 3D views.

Open `index.html` in a browser. The 3D view requires WebGL 2. Drag to rotate the face and double-click to return to the front view. Export saves the pose as JSON with weights from 0 to 1.

The facial movements are illustrative approximations. The textured mesh is designed for frontal viewing with limited rotation.

## Implementation

- Canvas 2D and Three.js r170 (MIT license included in the HTML).
- All assets are embedded. No build step or external requests are required.
- The interface is in Spanish.

## Controls

[Open FACS Studio](https://amazingsmash.github.io/facs-studio/)

The panel covers 45 facial actions and descriptors (01–46 except 03), eight head movements (51–58), six gaze movements (61–66) and eight behavior controls (50, 80–82, 84–85, 97–98). Context, visibility and associated movement codes are stored as annotations.

Select Ambos for bilateral changes. Izquierdo and Derecho refer to the avatar's own left and right. Thirty controls have separate channels. A wink defaults to the avatar's left. Use Ejecutar to trigger a single blink or wink.

The A–E buttons are animation shortcuts for 20%, 40%, 60%, 80% and 100%. These are illustrative weights, not calibrated clinical scores. Some codes are historical or descriptive. The version 2 JSON export groups weights and levels by control, with left and right values for paired controls.

References: [Carnegie Mellon FACS table](https://www.cs.cmu.edu/~face/facs.htm) and [additional action descriptors and movement codes](https://en.wikipedia.org/wiki/Facial_Action_Coding_System).
