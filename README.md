# Agent Valley

An interactive 3D multi-agent office built with **Three.js** in a single self-contained HTML file. Watch a small team of futuristic robot agents work in a modern HQ — collecting data cores, deploying AI modules, patrolling, running diagnostics — then click any agent, give it a task of your own, and watch it head to its home desk and report back.

## What It Does

- **Futuristic robot agents (Phase V1):** Rounded white robots with dark visors, glowing LED eyes that blink and change colour by status (thinking / working / done), role accessories you can recognise at a glance (Scout antenna, Harvester backpack, Builder helmet + tool, Guard shield, Medic cross, Coordinator halo), status rings, and cleaner nameplates with a status dot.
- **Smooth animation + smart movement (Phase V2):** Agents pathfind around desks, server racks, glass partitions, and lounge furniture (A* navigation grid with line-of-sight smoothing) instead of walking through them. Movement eases in and out, turns while moving, and agents deflect around each other instead of overlapping. Idle robots sway, scan, and glance at teammates; working robots type at their home desk, Harvesters carry data cores in both hands, Builders hammer at deployment pads, Medics gesture while checking in, and everyone celebrates when a task finishes. Each agent claims a home desk for assigned tasks, queueing beside it if the desk is shared.
- **Futuristic environment + information layer (Phase V3):** Pulsing floor light strips line the walkways, and selecting an agent draws a glowing guide trail along its current path to a destination ring. Data particles stream between working agents, the central HQ hologram, and the server room (more particles as more agents get busy). The hologram above the HQ core shows live busy/active/queue/done counts, desk and wall monitors display animated charts with the current task, and working robots carry a progress bar overhead. The HUD gains a dashboard strip (agents busy, tasks done this session, queue length), toast notifications for finished/cancelled tasks and deployed modules, and a day/night lighting toggle that is remembered between visits.
- **Camera + interaction polish (Phase V4):** Clicking a robot (in 3D or the roster) smoothly flies the camera to frame it; double-click or the Follow toggle keeps the camera tracking it as it moves, and Overview/Esc returns to the wide shot. Dragging or scrolling cancels a flight. Hovering a robot highlights it with a name/role/status tooltip. A minimap (bottom-left) shows the Conference, Server, and Lounge zones, the HQ core, and role-coloured agent dots — click it to move the camera there. The roster can be searched by name and filtered by role or busy/idle status, with a showing-count. Quality settings (Low/Medium/High) adjust pixel ratio, shadows, data-particle count, and live-screen refresh rate, and are remembered between visits (Medium matches the original look; no bloom/post-processing). Keyboard shortcuts: `Space` pause/resume, `1`/`2`/`3` speed, `A` add agent, `F` follow selected, `Esc` overview + deselect, `?`/`H` shortcuts help.
- **Autonomous agent roles:**
  - **Scouts:** Explore and inspect zones around the office.
  - **Harvesters:** Collect glowing data cores and sync them back to HQ. Cores recharge after a short cooldown.
  - **Builders:** Claim deployment pads and, once enough data cores are banked (4 per module), deploy AI modules around the office.
  - **Guards:** Patrol the HQ floor.
  - **Medic:** Cycles through teammates, walking over to check in on each one.
  - **Coordinator:** Oversees the team from the central HQ pad.
- **Assign tasks (Phase 1 + Brain v1):** Click any agent in the 3D scene or the roster, type a free-text task, and assign it. The agent walks to its home desk, shows a thinking/working bubble, and returns a result in the task board. Multiple tasks queue per agent, and agents return to their background behaviour when their queue empties.
  - > **Real AI (Brain v1):** In the **🧠 AI Brain** panel (top-left), paste your own free API key and the robots answer for real, using their name, role, and personality as their system prompt. Providers: **Gemini** (default `gemini-3.5-flash-lite`), **Groq**, and **OpenRouter** — the model name is editable if a provider renames theirs. Results are labelled with the provider + model; wrong keys, rate limits, and network problems show a plain-English failure on the task instead of a fake success. Brain v1 answers from the model's knowledge only — no live web browsing, files, or code execution yet.
  - > **Getting a free Gemini key:** Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey), sign in with a Google account, create an API key (free, no card), then paste it into the AI Brain panel and press **Save key**. That's it — assign a task and watch the robot answer.
  - > **Key privacy:** Your key is stored **only in your browser's localStorage on your device** — never in this code, never on GitHub, and never sent anywhere except directly to the provider you picked. Don't share it in chat or screenshots. **Clear key** removes it from the browser. With no key (or Mock mode), results are clearly labelled mock/pretend answers. Note: free tiers may use prompts to improve the provider's products, so don't put private information in tasks.
- **Task board & activity log:** Every assigned task with its agent, status (queued / working / done / cancelled), prompt, and result, plus a running feed of office activity.
- **Agent editor:** Rename agents, change their role, and edit their personality/system prompt (used as their real system prompt in Brain v1) and model label.
- **Spawn custom agents:** Add new agents (Scout, Harvester, Builder, Guard, or Medic) with a custom name and starting behaviour, up to 30 total.
- **Persistence:** Your roster (including spawned, removed, and edited agents), tasks, activity, banked data cores, carried cores, and deployed AI modules are saved in `localStorage` and restored on reload. Queued tasks resume (all of them, however many); a task that was mid-flight is safely re-queued. If another tab changes the save, this tab pauses saving and offers a reload instead of overwriting it.
- **Simulation controls:** Pause/resume, adjust speed from `0.25x` to `3x`, collapse the HUD, and orbit/zoom/pan the camera. The layout adapts to smaller screens.

- **A+C aesthetic restyle:** Cozy isometric diorama meets clean white minimal — warm pale-wood plank floor and white walls on a navy diorama plinth with teal glow trim, wood desk tops, pastel furniture, bookshelf, rugs, floor/pendant lamps, wall art and window glow, bigger cuter robots with pastel role accents, and light glassy HUD panels. Day is warm and bright; night is navy with neon glow. Layout, navigation, and all features unchanged.
- **Bug-fix pass:** Minimap no longer covers the HUD (and hides on narrow screens); the Coordinator/hold agents can't be shoved off their spot; clicking/hovering respects walls and furniture; deployed modules are solid obstacles; night mode is properly dark on Three r160; camera flights avoid ending behind partitions and zoom goes closer; role changes upload carried cores instead of stranding them; removing an agent cancels its camera flight/follow/hover.

## Tech Stack

- **Three.js (`0.160.0`)** via ES module `importmap`
- **OrbitControls** for camera navigation
- PBR materials with a room-environment reflection map, soft directional shadows (`PCFSoftShadowMap`), and procedural canvas textures/meshes — no external assets
- Zero build tools or dependencies required

## Running Locally

Just open `index.html` directly in any modern browser, or serve the folder with any static server:

```bash
npx serve .
```

Note: the Three.js library is loaded from a CDN, so an internet connection is needed the first time you open it.

## Roadmap

- **Brain v2 — Streaming + memory:** answers appearing word by word, and each robot remembering its own conversation.
- **Public mode:** a small backend/proxy holding the key as a secret, so Agent Valley can be shared by link without every visitor needing their own key.
- **Phase 3 — Orchestration:** the Coordinator breaking a big goal into subtasks, delegating to the team, and combining results; tools (web search first) with user approval.
