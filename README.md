# Traffic & Crowd Counter (OpenCV.js)

Browser version of `traffic_counter.py`. Counts objects crossing a virtual line in a fixed-camera video. All processing happens client-side; no video is uploaded anywhere.

## Pipeline
1. MOG2 background subtraction (`cv.BackgroundSubtractorMOG2`)
2. Shadow removal (threshold at 200) + morphological open / close / dilate
3. `cv.findContours` → bounding boxes + centroids (filtered by min area)
4. Centroid tracker (greedy nearest-neighbor matching, same as the Python version)
5. Direction-aware line-crossing count (each ID counted once)

## Features
- Sources: upload a video, live webcam, or a built-in synthetic test (known answer: 3 down, 2 up)
- Drag the counting line on the video; horizontal or vertical
- Tunable settings: min area, MOG2 varThreshold, max centroid jump, ID timeout, warm-up frames, analysis fps
- Live foreground-mask view
- Event log, per-minute summary, cumulative crossings chart
- CSV export and annotated video recording (.webm)
- Accuracy check against a manual count

## Files
| File | Purpose |
|---|---|
| `index.html` | Page layout |
| `style.css` | Styles (responsive) |
| `app.js` | Pipeline, tracker, UI |
| `opencv.js` | OpenCV.js 4.10 (WebAssembly, vendored so the site has no external dependency) |
| `netlify.toml` | Netlify config (publish root, cache headers) |

## Run locally
OpenCV.js must be served over HTTP (not opened as a file):
```
python -m http.server 8000
```
Then open http://localhost:8000

## Deploy to Netlify
- **Drag and drop:** go to app.netlify.com → Add new site → Deploy manually, and drop this folder.
- **From GitHub:** push this folder to a repo, then Add new site → Import from Git. No build command; publish directory is `.`.

## Notes
- Uploaded videos are processed frame by frame by seeking, so results don't depend on CPU speed. 30 fps is most accurate; 10–15 fps is faster for long clips.
- Browsers play MP4 (H.264) and WebM. Other formats may need converting first.
