# Lily Point-Lines

An animated lily artwork generated with HTML, JavaScript, and WebGL. The flowers are drawn from many colored points and lines rather than loaded from an image.

## Features

- Three open lilies, a bud, a wilted flower, leaves, and stems
- Procedurally shaped petals with color, spots, and fine details
- Gentle animation and mouse-controlled movement
- Black background

## Run locally

1. Open the project folder in Visual Studio Code.
2. Right-click `index.html` and choose **Open in Integrated Browser**.
3. If VS Code asks whether to trust the folder, trust the project folder before opening the preview.

No extra libraries or build steps are required. Use a browser with WebGL support.

## Controls

- Move the mouse over the preview to change the flower’s angle.
- Press **Space** to pause or resume the animation.

## How it works

JavaScript calculates the flower parts and places colored points on their surfaces. WebGL draws those points and lines, while shaders add subtle movement.
