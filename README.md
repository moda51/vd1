# DISTORTION LAB

Interactive generative image distortion website.

## Features
- Upload JPG/PNG/WebP images (processed locally in browser)
- Drag the image to trigger neighbor-coupled spring motion
- Mixed, color-sensitive and normal propagation modes
- Irregular direction reversal, rotated forces, delays, and impulses
- Lines connecting original and displaced positions
- Adjustable impact (66%), chaos (75%), residue (80%) and grid size (8px)
- PNG export and WebM recording

## Run
Open `index.html` in a browser, or enable GitHub Pages for the repository.

## Deploy to GitHub Pages
Repository Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save.

For private repositories, GitHub Pages availability depends on your GitHub plan. A public repository is the simplest option for free Pages hosting.

## Notes
- The current canvas is 800 × 1000, with an aspect ratio of 4:5.
- Browser video recording exports WebM; convert to H.264 MP4 at 1080 × 1350 and 30fps for final submission.
- This is a prototype; test browser performance with smaller grid sizes before high-density work.
