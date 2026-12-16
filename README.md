# Headshot Tracker

[Open the live demo](https://headshot-tracker.apoorvdarshan.com) and allow camera access. A red crosshair follows your forehead in a mirrored webcam view. Raise both open hands to bring out the angry cat.

https://github.com/user-attachments/assets/342c46ec-6ec1-4256-bddd-33932e162ca0

## Try the gestures

Click **☰** to open the Gesture Guide. The cat clip can play with sound.

| Try this | Watch for |
| --- | --- |
| Move your head from side to side | The crosshair moves with you and the **Target Lock** coordinates update. |
| Hold both palms toward the camera, fingers pointing up | Green dots mark your hands and the cat clip loops. |
| Move one hand out of view or close both fists | The clip disappears and resets for the next round. |

**Seeing green dots but no cat?** Keep both hands in frame and move them closer to the camera. The demo checks whether each index fingertip is more than 10% of the frame height above or below its thumb tip. It can see both hands even when the gesture doesn't register.

## Run locally

With Git and Python 3 installed:

```sh
git clone https://github.com/apoorvdarshan/headshot-tracker.git
cd headshot-tracker
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). There's no build step. You'll need an internet connection to load MediaPipe and Font Awesome from their CDNs.

## How it works

[JavaScript](app.js) sends each camera frame through MediaPipe Face Detection and Hands in the browser. It draws the mirrored image and overlays on an HTML canvas. The [CSS](style.css) handles the responsive layout and neon green controls.

Camera frames are processed locally. The hosted demo also uses a [visitor counter](visits.js) that stores the last counted date in browser storage. It skips local development URLs.

Created by [Apoorv Darshan](https://github.com/apoorvdarshan) · [MIT License](LICENSE) · [Star the project on GitHub](https://github.com/apoorvdarshan/headshot-tracker)
