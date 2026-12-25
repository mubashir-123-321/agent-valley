# Agent Valley

An interactive 3D autonomous multi-agent simulation built with **Three.js** in a single self-contained HTML file. Watch a tiny society of specialized agents gather resources, patrol territory, diagnose teammates, and construct a base in real time.

## What It Does

- **Autonomous Agent Roles:**
  - **Scouts (`Scout-1`, `Scout-2`):** Roam and survey random sectors across the valley.
  - **Harvesters (`Harvester-1` to `Harvester-3`):** Locate glowing crystal nodes, collect them, and deliver materials back to Headquarters. Crystals regenerate after a short cooldown.
  - **Builders (`Builder-1`, `Builder-2`):** Claim open construction sites, wait for enough harvested materials (4 per structure), and construct buildings around the base.
  - **Guards (`Guard-1`, `Guard-2`):** Patrol opposite sides of the headquarters perimeter.
  - **Medic (`Medic-1`):** Cycles through field agents, moving from teammate to teammate to run diagnostics.
  - **Coordinator:** Oversees the field agents from Headquarters.
- **Live HUD & Roster:** Tracks total harvested materials, completed buildings (`0 / 6`), and real-time status updates for every agent.
- **Spawn Custom Agents:** Add new agents (`Scout`, `Harvester`, `Builder`, `Guard`, or `Medic`) with a custom name and starting task directly from the HUD.
- **Dynamic Task Assignment & Inspection:** Click any agent in the 3D scene or roster to inspect its live status, reassign its task on the fly (`Survey Sector`, `Gather Crystals`, `Build Structures`, `Patrol Base`, `Run Diagnostics`, or `Hold Position`), or remove it.
- **Simulation Controls:** Pause/resume the simulation or adjust speed from `0.25x` to `3x`, with full orbit, zoom, and pan camera controls.

## Tech Stack

- **Three.js (`0.160.0`)** via ES module `importmap`
- **OrbitControls** for camera navigation
- Soft directional shadows (`PCFSoftShadowMap`), hemisphere lighting, and procedural 3D meshes
- Zero build tools or dependencies required

## Running Locally

Just open `index.html` directly in any modern browser, or serve the folder with any static server:

```bash
npx serve .
```
