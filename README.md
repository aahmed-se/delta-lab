# Delta Lab

[**Open the interactive wind tunnel →**](https://aahmed-se.github.io/delta-lab/)

[![A delta-wing model in the wind tunnel with blue Mach cones and glowing exhausts](preview.jpg)](https://aahmed-se.github.io/delta-lab/)

Start at Mach 2 and switch to **Schlieren** for a side view of the wave fronts. Try **Sweep** to watch the flow change from subsonic to transonic and then supersonic. Pause at any point to inspect the model.

## Controls

| Action | Input |
| --- | --- |
| Orbit | Drag |
| Zoom | Scroll, pinch or use `+` and `−` |
| Pan | Shift-drag or use two fingers |
| Reset camera | Double-click or press `H` |
| Wind tunnel, schlieren, shadowgraph | `1`, `2`, `3` |
| Pause or resume | Space |
| Toggle afterburner | `B` |

Use the sliders for Mach number, pitch and yaw. In the optical views, adjust the gain to change contrast. In schlieren mode you can also rotate the knife edge.

## What the model shows

Delta Lab is an educational visualization of a fictional aircraft on a rear balance sting. Ideal-gas relations give the Mach angle, dynamic pressure and stagnation temperature. The density field and wave drag curve are illustrative. The **Model notes** panel explains the assumptions and links to reference material.

## Run locally

[Download index.html](https://github.com/aahmed-se/delta-lab/raw/refs/heads/main/index.html) and open it in a browser with WebGL 2 support. No build step is needed. The aircraft, tunnel, effects, shaders and controls are all defined in that file.

The page loads Three.js r180 from jsDelivr when available. A bundled fallback lets the saved page run offline. The Three.js MIT license is included in the file. The preview image is for link previews and this README only.
