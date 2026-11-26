# Celestial Tides 3D

An interactive, self-contained 3D WebGL simulation of the **Sun, Earth, Moon, and Sea Tides** built with **Three.js**, procedural Canvas textures, and custom GLSL shaders (zero external image assets required).

## Features

- **Dual Synchronized Views (`Split-Screen`, `Orbital Space`, `Coastal Ocean`)**
  - **Interface 1 — Orbital Space View:** Sun, Earth, Moon, orbital paths, gravitational pull vectors, glowing coastline marker pin, and a dynamic 3D **Tidal Bulge shell** driven by second-degree Legendre tidal potential $P_2(\cos\psi)$.
  - **Interface 2 — Coastal Ocean & Sea Waves View:** Zoomable 3D shoreline with sloping seabed, wet-sand shader, wooden pier, coastal rocks, a vertical meter-scale **tide-gauge ruler**, dynamic day/night/eclipse sky, and animated GLSL Gerstner ocean waves.
- **Direct 3D Manipulation & Precision Controls**
  - Click and drag the **Sun**, **Moon**, or **Earth** directly in 3D space, or use sliders for Moon Orbital Angle (`0°–360°`), Moon Orbital Tilt (`-5°` to `+5°`), Moon Distance (Perigee–Apogee), Sun Position, Earth Rotation, and Playback Speed.
- **Moon Phases & "Perfect Sync" Eclipses**
  - Live **Moon Phase Viewer** with exact illumination percentage.
  - **Solar Eclipse** (`0°` tilt conjunction): Ray-traced umbral/penumbral shadow on Earth, darkened coastal sky, and Peak Spring Tide alert.
  - **Lunar Eclipse** (`0°` tilt opposition): Earth's umbral shadow shifts the Moon to a copper-red **Blood Moon** at maximum Spring Tide force.
- **One-Click Presets & Live Telemetry HUD**
  - Presets for **High Tide**, **Low Tide**, **Spring Tide**, **Neap Tide**, **Solar Eclipse**, and **Lunar Eclipse** with an optional **Perigee (Supermoon)** toggle.

## Running Locally

Open `index.html` directly in any modern browser, or serve the folder over HTTP:

```bash
python -m http.server 8000
```

## License

MIT License — see [LICENSE](./LICENSE).
