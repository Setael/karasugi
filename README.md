<p align="center"><img src="icon.png" width="96" alt=""></p>

<h1 align="center">Karasugi</h1>

<p align="center">A timed figure-drawing (croquis) app for Windows that works from your own reference photos,<br>with a posable mannequin that finds photos in the pose you're after.</p>

<p align="center"><a href="../../releases/latest"><b>Download the latest version</b></a></p>

---

This repository holds Karasugi's installers and release notes. The app's source code isn't public.

## What it does

- **Timed sessions.** Pick folders or collections and set the number of poses, how long each lasts and the breaks between them, or build a class schedule that starts with quick gestures and moves on to longer poses (or pick a preset such as *Warm-up class* or *Gesture blitz*). Space pauses, ← → move between poses, F11 goes fullscreen. You can flip the image, view it in grayscale, see its values, put a 3×3 grid over it or blur it as if squinting.
- **Your library stays where it is.** Point Karasugi at your reference folders and it indexes them in place. Nothing is copied or moved, and it copes with 100,000+ images. You can make collections, hide images you never want to see again, and get tag suggestions from folder names.
- **Pose search.** Pose the 3D mannequin, or just its head or a hand, and Karasugi finds the photos in your library with the closest pose, from any angle. Click **Similar poses** on any photo to find more like it.
- **Copy a pose from a picture.** Open any photo, drawing or statue picture and the mannequin takes that figure's pose. Then turn it round to see the pose from another side, or search your library with it. For better copies, download SAM 3D Body (2 GB, optional) under Settings → Copy pose.
- **History and drawings.** Every session is logged. Afterwards you can photograph or scan your drawings and pair them with the poses they came from, then look back by week, month or all time.
- **Online sources (optional).** Mix free photos from Unsplash (and Pexels, if you have a key) into sessions.

Everything runs on your own computer. The pose and depth models are included and run offline; your library and its index never leave your machine.

## Install

1. Download `Karasugi_x.y.z_x64-setup.exe` from the [latest release](../../releases/latest).
2. Run it. It installs for your user account only, without admin rights.
3. Windows SmartScreen may say *"Windows protected your PC"* because the installer isn't code-signed yet. Click **More info → Run anyway**.

Each release lists the installer's SHA-256, so you can check your download with `Get-FileHash Karasugi_x.y.z_x64-setup.exe` in PowerShell.

**Needs:** Windows 10 or 11, 64-bit. About 280 MB of disk for the app, plus the thumbnail cache (its size can be capped in Settings). No GPU is needed.

## First run

1. **Point Karasugi at your reference folders.** Add one or more folders; it scans them and makes thumbnails in the background.
2. **Start a session** from *New session*, or browse the *Library*.
3. **For pose search,** click **Analyse poses** (in *Library* or the pose search screen). It reads the pose in every image once, which takes a while on a large library (it shows how long is left), and keeps new images up to date after that. Search works on whatever has been analysed so far.

Your data lives in `%APPDATA%\com.karasukey.croquis`. Settings → *Your data* opens it. Uninstalling leaves it in place.

## Updating

Run the newer installer over the old one. Your library, history and settings are kept.

## Problems and ideas

Open an [issue](../../issues). Saying which version you have (Settings shows it) and what you were doing helps.

## Licence and credits

Karasugi is free to download and use; see [LICENSE.md](LICENSE.md). It includes these models and components, each under its own licence (full texts in [`licenses/`](licenses)):

| Component | Used for | Licence |
|---|---|---|
| [RTMPose](https://github.com/open-mmlab/mmpose/tree/main/projects/rtmpose) body and hand, [YOLOX](https://github.com/Megvii-BaseDetection/YOLOX) (Human-Art) | finding people and their joints | Apache-2.0 |
| [BlazePose GHUM 3D](https://ai.google.dev/edge/mediapipe/solutions/vision/pose_landmarker) | which way limbs point, for copying a pose | Apache-2.0 |
| [Depth Anything V2](https://github.com/DepthAnything/Depth-Anything-V2) (small) | depth for pose search | Apache-2.0 |
| [CLIP](https://github.com/openai/CLIP) ViT-B/32 | tag suggestions | MIT |
| [SAM 3D Body](https://github.com/facebookresearch/sam-3d-body) (optional download, [ONNX export](https://github.com/Setael/karasugi-models)) | whole-body 3D for copying a pose | SAM License |
| [GNM](https://github.com/google/GNM) face landmarks (small) and 3D head | the Reilly rhythm lines on pictures, head angle search | Apache-2.0 |
| [ONNX Runtime](https://onnxruntime.ai) | running the models | MIT |
| [BodyChan / BodyKun](https://blendswap.com/blend/23521) by vinchau | the mannequin | CC0 1.0 |
| [Potta One](https://github.com/go108go/Potta), [New Tegomin](https://github.com/nagamaki008/NewTegomin) | the logo lettering | SIL OFL 1.1 |

Built with [Tauri](https://tauri.app), [React](https://react.dev) and [three.js](https://threejs.org).
