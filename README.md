<p align="center"><img src="screenshots/icon.png" width="96" alt="BeatGrid app icon"></p>
<h1 align="center">BeatGrid</h1>
<p align="center"><b>A pocket drum machine and bass synth.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="BeatGrid screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="BeatGrid screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="BeatGrid screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="BeatGrid screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="BeatGrid screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="BeatGrid screen 6"></p>

## About

BeatGrid is a drum machine that fits in your pocket. Every sound is synthesized live, with no samples: kick, snare, closed and open hats, clap, tom, rim and a resonant bass line you can tune note by note.

Tap out a 16-step pattern, add accents, set tempo and swing, and mix each track with mute, solo and volume. Build four patterns and chain them into a song. Stuck for ideas? Randomize a groove, load a preset such as boom bap, house, trap or funk, or spread hits evenly with the Euclidean rhythm generator.

A 3D speaker on the home screen pumps in time with your beat.

## Features

- 8 synthesized tracks: drums plus bass
- 16-step sequencer with accents
- Tempo, swing and master volume
- Patterns A–D and a song chain
- Mute, solo and per-track volume
- Euclidean rhythm generator and genre presets
- 3D speaker that pulses with the music

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/beatgrid/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/beatgrid.git
cd beatgrid
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.beatgrid` |
| Category keywords | drum machine, beat maker, sequencer, synth, music production, rhythm |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
