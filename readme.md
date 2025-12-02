JavaScript Explanation — 360° Curved Strip Hero

Your JavaScript is divided into three core systems:

Text tilt based on mouse movement

Infinite auto-scrolling image track

Mouse drag control with curved scaling effect

1. Text Mouse Tilt (3D Parallax Interaction)
const hero = document.getElementById("hero");
const title = document.getElementById("heroTitle");


These select:

The full hero section

The heading that will rotate in 3D

Mouse Tracking Logic
hero.addEventListener("mousemove", e => {


Runs on every mouse movement inside the hero.

const r = hero.getBoundingClientRect();


Retrieves:

Width

Height

Position of the hero relative to the viewport

Cursor Normalization
const x = e.clientX - r.left;
const y = e.clientY - r.top;


Converts cursor coordinates to local hero coordinates.

const normX = (x - r.width/2) / (r.width/2);
const normY = (y - r.height/2) / (r.height/2);


This converts cursor position into a normalized range from -1 to +1:

0 at center

-1 at left/top

+1 at right/bottom

This ensures proportional and smooth rotation.

Rotation Calculation
const rotYText = normX * 16;
const rotXText = normY * -12;


rotateY reacts to horizontal movement

rotateX reacts to vertical movement

Multipliers control rotation intensity

Applying the Transformation
title.style.transform =
  `rotateX(${rotXText}deg) rotateY(${rotYText}deg)`;


Applies real-time GPU-accelerated 3D rotation.

Reset on Mouse Exit
hero.addEventListener("mouseleave", () => {
  title.style.transform = "rotateX(0deg) rotateY(0deg)";
});


Resets the heading when the cursor exits the hero.

2. Infinite Auto-Scrolling Image Track
State Variables
let pos = 0;
let speed = -1.2;
let dragging = false;
let startX = 0;
let startPos = 0;

Variable	Purpose
pos	Current translate position
speed	Automatic scrolling speed
dragging	Drag state flag
startX	Drag start mouse X
startPos	Track position at drag start
Infinite Loop Logic
const width = track.scrollWidth / 2;


Images are duplicated, so half width is the seamless loop boundary.

if (pos <= -width) pos += width;
if (pos >= 0) pos -= width;


This wraps the translation to create an infinite scrolling illusion.

Animation Loop
function animate() {
  if (!dragging) pos += speed;


Automatic movement only runs when not dragging.

track.style.transform = `translate3d(${pos}px, 0, 0)`;


translate3d is used for:

GPU acceleration

No layout reflow

Smooth frame updates

requestAnimationFrame(animate);


This drives a continuous animation loop synced with display refresh rate.

3. Curved 360° Scaling and Rotation Effect

This creates the rounded cinematic depth illusion.

Center Calculation
const wrapRect = stripWrapper.getBoundingClientRect();
const centerX = wrapRect.left + wrapRect.width / 2;


Computes the center of the visible strip.

Per-Image Position Measurement
const imgCenter = r.left + r.width / 2;


Finds each image’s center relative to the viewport.

let t = (imgCenter - centerX) / (wrapRect.width / 2);


t is a normalized position value between -1 and +1:

Value	Position
-1	Extreme left
0	Center
+1	Extreme right
Perspective Mapping
const scale = 1 + Math.abs(t) * maxScaleBoost;
const angle = t * maxAngle;


Images farther from center scale up

Images rotate inward using rotateY

This simulates a cylindrical depth effect

Applying the Curve Transform
img.style.transform = `scale(${scale}) rotateY(${angle}deg)`;


Each image receives real-time scale and rotation updates every frame.

4. Mouse Drag Control System
Drag Start
stripWrapper.addEventListener("mousedown", e => {
  dragging = true;
  startX = e.clientX;
  startPos = pos;
});


Stores:

Initial mouse X

Track X position at drag start

Drag Movement
window.addEventListener("mousemove", e => {
  if (!dragging) return;
  pos = startPos + (e.clientX - startX);
});


Directly maps mouse movement to track translation.

Drag End Handling
["mouseup","mouseleave"].forEach(ev =>
  window.addEventListener(ev, () => dragging = false)
);


Ensures drag always stops safely.

Final System Overview
Feature	Implementation
3D Text Parallax	Normalized cursor → rotateX/rotateY
Infinite Scroll	Duplicated images → width wrapping
Curved Depth	Distance-based scale + rotate
Drag Control	Manual position override
Performance	translate3d + requestAnimationFrame