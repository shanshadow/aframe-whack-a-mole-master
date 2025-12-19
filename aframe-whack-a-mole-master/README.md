````markdown
# Mole Acre — A-Frame Whack-a-Mole

A small VR-style whack-a-mole game built with A-Frame. The project uses an HTML scene and simple JavaScript to spawn moles, track score, and play sounds. It works with a cursor (mouse or VR gaze) and does not require motion controllers.

## Short Description

This is a lightweight A-Frame project demonstrating interactive 3D content in the browser. Players tap or click moles as they appear to earn points. The game includes models, sounds, and a simple control script.

## Demo

Try the live demo: https://acodedoer.github.io/aframe-whack-a-mole/

## Features

- Uses A-Frame for WebVR/WebXR-friendly scenes
- Click/gaze interaction through the default cursor
- Simple scoring and time-based gameplay
- Includes 3D models and sound effects

## Run locally

You can run the game locally by serving the folder over HTTP (browsers block some model/audio loading from `file://`). Example using Python 3's simple server:

```powershell
Set-Location -LiteralPath 'd:\Dharsahn\Downloads\aframe-whack-a-mole-master'
python -m http.server 8000
# then open http://localhost:8000/ in your browser
```

Or use any static file server such as `live-server`, `http-server` (npm), or similar.

## Configure

Open `mole_acre.js` to tweak gameplay settings such as spawn rate, game duration, and difficulty.

## License

This project does not include a license file. Add one (for example, `LICENSE`) if you want to specify reuse permissions.

````

# Mole Acre

A VR whack-a-mole game.

## Description

A simple virtual-reality whack-a-mole game created using AFrame. It uses a cursor for interaction and does not require controllers.

## Getting Started

### Demo
You can [try out the game by following this link](https://acodedoer.github.io/aframe-whack-a-mole/)

### Install and Run
1. Clone the repo
   ```sh
   git clone https://github.com/acodedoer/aframe-whack-a-mole.git
   ```
2. Configure the game
   You can set the duration of the game using the string gameDuration property of the control component (a "short" game lasts 30 seconds, while "long" game lasts 45 seconds). You can also adjust the game difficulty using the boolean popMultiple property of the control component (true displays multiple moles at a time while false displays a single mole at a time)
   
