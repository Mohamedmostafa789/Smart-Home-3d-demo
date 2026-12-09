# Smart Home System & 3D Marketing Simulation — AI Agent Handoff

> **How to use this file on another PC:**
> Clone `https://github.com/Mohamedmostafa789/Smart-Home-3d-demo.git` and tell your AI agent:
> *"Read `AGENT_HANDOFF.md` and continue working on this project."*

---

## 1. Project Overview & User Goals

The user (**Mohamed Mostafa**) has a real local **Home Assistant** smart home installation and is building client-facing marketing demos to show customers how the full system works.

This project has **two parts**:
1. **Live Home Assistant Dashboard** (`http://homeassistant.local:8123/home-control/`): Restructured from 2 tabs into 9 per-area tabs with Cover image upload placeholders and All On / All Off / Toggle All controls (100% built-in offline cards).
2. **Interactive 3D Smart Home Marketing Simulation** (`index.html`, hosted live via GitHub Pages): A standalone, zero-dependency, 100% offline 3D WebGL simulation demonstrating the entire real hardware and software ecosystem for clients on phones, tablets, laptops, and Smart TVs.

---

## 2. Repository & Deployment Info

- **GitHub Repository**: `https://github.com/Mohamedmostafa789/Smart-Home-3d-demo` (branch: `main`, public)
- **Live GitHub Pages URL**: `https://mohamedmostafa789.github.io/Smart-Home-3d-demo/`
- **GitHub Actions Workflow**: `.github/workflows/deploy-pages.yml`
  - Auto-deploys on every push to `main` (and via `workflow_dispatch`).
  - Uses `actions/checkout@v4`, `actions/configure-pages@v5` (`enablement: true`), `actions/upload-pages-artifact@v3`, and `actions/deploy-pages@v4`.
- **Files in the Repo**:
  - `index.html` — The complete self-contained 3D Smart Home Simulation (pure HTML/CSS/JS + WebGL1 + 2D Canvas HUD; zero external CDNs).
  - `.github/workflows/deploy-pages.yml` — GitHub Pages auto-deploy workflow.
  - `.nojekyll` — Disables Jekyll processing for static serving.
  - `README.md` — Repo summary & Pages notes.
  - `AGENT_HANDOFF.md` — This handoff guide.
- **Note on Original PC**: The original working file was also mirrored at `e:\System-main\smart_home_3d_simulation.html`. On a new PC, `index.html` in this repo is the single source of truth (git commit `828ee7e` + this handoff commit).

---

## 3. Real Physical Smart Home Architecture

Always preserve accuracy to the user's real installation when extending the simulation:

1. **Central Home Assistant Server + Local Network**:
   - Runs locally at `http://homeassistant.local:8123` (Home Assistant Core `2026.11.1`, HA OS `18.4`, Frontend `20261028.5`).
   - Currently operates **without internet access** — 100% local LAN control (~12ms latency), zero custom Lovelace resources/HACS installed.
2. **Per-Room Distributed ESP32-C3 Mini + Solid-State Relays (SSR)**:
   - **Each of the 8 rooms has its own separate ESP32-C3 Mini + Solid-State Relay (SSR) box** mounted inside that room.
   - All 8 separate room ESP32-C3 nodes connect over Local Wi-Fi in a star topology to the central **Home Assistant Server**.
3. **Manual Wall Switches + 2-Way Defiter (ديفيتير / SPDT Changeover) Wiring**:
   - Every room retains normal physical **Manual Wall Switches** on the wall.
   - Each light is wired in a **2-Way Defiter (XOR changeover)** circuit between the **Manual Wall Switch** and that room's **Solid-State Relay (SSR)**.
   - **Key marketing selling point (100% Fail-Safe)**: Even if the **Home Assistant Server** or **Wi-Fi** goes completely OFF, flipping the physical wall switch still controls the 220V room lights directly. When the server is online, physical wall switches and smart apps stay synchronized.
4. **All Control Channels Used by the User**:
   - **Smartphone App** (Home Assistant local app)
   - **Wall-Mounted Tablet** (always-on wall panel controlling all house lights)
   - **Smart TV** (Home Assistant account open on the Living Room TV showing dashboard & live cameras)
   - **Amazon Alexa** (voice integration — requires internet for cloud voice, while local LAN + wall switches continue working offline)
   - **Physical Manual Wall Switches** (Defiter wiring in every room)

---

## 4. Exact Home Assistant Rooms, Entities & Relays

All 8 areas, 41 switch channels, and 2 cameras from the user's live Home Assistant dashboard (`Home Control`):

| # | Area Tab | Path | MDI Icon | Relays / Entities |
|---|---|---|---|---|
| 1 | **Kitchen** | `kitchen` | `mdi:silverware-fork-knife` | `switch.module3_controller_relay_5` (Spotlight), `switch.module3_controller_relay_6` (LED Profile Under), `switch.module3_controller_relay_7` (LED Profile 1), `switch.module3_controller_relay_8` (LED Profile 2) |
| 2 | **Toilet** | `toilet` | `mdi:toilet` | `switch.module3_controller_relay_3` (Toilet) |
| 3 | **Living Room** | `living-room` | `mdi:sofa` | `switch.module7_controller_relay_1` (TV Back Light), `switch.module7_controller_relay_2` (Curtain Light), `switch.module7_controller_relay_3` (Ceiling Light), `switch.module7_controller_relay_4` (Pendant Light), `switch.module7_controller_relay_5` (Chandelier), `switch.module7_controller_relay_6` (Ceiling LED Profile), `switch.module7_controller_relay_7` (Spotlight), `switch.module7_controller_relay_8` (Wall LED Profile), `switch.module3_controller_relay_4` (Wall Sconce) |
| 4 | **First Bedroom** | `first-bedroom` | `mdi:bed` | `switch.living_room_module1_controller_relay_1` (Ceiling Light), `switch.module1_controller_relay_2` (Curtain Light), `switch.module1_controller_relay_3` (Spotlight), `switch.module1_controller_relay_4` (Chandelier), `switch.living_room_module1_controller_relay_5` (Left Pendant), `switch.living_room_module1_controller_relay_6` (Right Pendant), `switch.module5_controller_relay_1` (Balcony) |
| 5 | **Second Bedroom** | `second-bedroom` | `mdi:bed-outline` | `switch.module5_controller_relay_1` (Balcony), `switch.module5_controller_relay_5` (Spotlight), `switch.module5_controller_relay_6` (Ceiling Light), `switch.module5_controller_relay_7` (Curtain Light), `switch.module5_controller_relay_8` (Chandelier) |
| 6 | **Bathroom** | `bathroom` | `mdi:shower` | `switch.module2_controller_relay_1` (Spotlight), `switch.module2_controller_relay_2` (LED Profile), `switch.module2_controller_relay_3` (Shower & Sink LED), `switch.module2_controller_relay_4` (Shower Spotlight) |
| 7 | **Corridor** | `corridor` | `mdi:door-open` | `switch.module9_controller_relay_1` (Bath Spotlight), `switch.module9_controller_relay_2` (Bath LED Profile), `switch.module3_controller_relay_1` (Kitchen Spotlight), `switch.module3_controller_relay_2` (Kitchen LED Profile) |
| 8 | **Dining Room** | `dining-room` | `mdi:table-furniture` | `switch.module6_controller_relay_1` (Wall Sconce), `switch.module6_controller_relay_2` (Balcony), `switch.module6_controller_relay_4` (Chandelier), `switch.module6_controller_relay_5` (Curtain Light), `switch.module6_controller_relay_6` (Spotlights), `switch.module6_controller_relay_7` (LED Profile), `switch.module6_controller_relay_8` (Entrance Light) |
| 9 | **Cameras** | `cameras` | `mdi:cctv` | `camera.living_room_cam01` (CAM01), `camera.living_room_cam02` (CAM02) |

*(Note: Ask the user directly for their Home Assistant username/password if you need to edit the live Home Assistant dashboard again — credentials are intentionally omitted from this public repo.)*

---

## 5. What Was Completed So Far

### A. Live Home Assistant Dashboard (`Home Control`)
- Converted the original 2-tab (`Home` + `Cameras`) dashboard into **9 top icon tabs** (one per area + `Cameras`).
- Inside each area tab (`type: sections`, `max_columns: 2`, `column_span: 2`):
  1. Area title heading with MDI icon.
  2. Full-width **Upload `<Room>` Cover Image** placeholder button (`mdi:image-plus`, `rows: 3`, navigates to `/home-control/<path>?edit=1` so the user can upload their own room photos later using HA's built-in Picture card uploader).
  3. 3 equal-width control buttons in a `horizontal-stack`: **All On** (`switch.turn_on`), **All Off** (`switch.turn_off`), and **Toggle All** (`switch.toggle`) targeting all relays in that tab via `action: perform-action`.
  4. All original relay `tile` cards preserved verbatim.

### B. 3D Smart Home Marketing Simulation (`index.html`)
Built as a single **100% offline, zero-dependency** HTML file (~1,150 lines) containing:
- **Pure WebGL1 3D Architectural Engine** (Section 3 & 4 of `index.html`):
  - Procedural meshes: `box`, `cyl` (20-segment cylinder), and `sph` (UV sphere).
  - Fragment shader (`FS_SRC`) with 7 procedural material types: matte plaster with floor AO (`0`), European oak hardwood parquet (`1`), porcelain floor tiles (`2`), veined marble (`3`), reflective tinted glass/mirror (`4`), woven fabric (`5`), and brushed brass/chrome (`6`).
  - **8 room-bounded dynamic point lights** (`uLightPos`, `uLightCol`, `uLightBox`) so turned-off rooms remain genuinely dark while lit rooms glow warmly with realistic doorway spill.
  - **Dynamic WebGL canvas textures** rendered live onto the 3D **Smart TV** screen (`Home Assistant • Cameras & Living` + `CAM01`/`CAM02`) and 3D **Wall Tablet** screen (`HOME CONTROL TABLET` with live color-coded room status tiles).
  - Realistic curved furniture & fixtures: 6-bulb brass chandeliers, round recessed spotlights, hanging bedside spherical pendants, oval marble coffee table, 3 kitchen island barstools, flowing pleated curtains, potted plants, vessel bathroom sink & rain showerhead, round Alexa Echo Dot with animated cyan ring, and outdoor balcony lounge furniture.
- **Per-Room Hardware & Clickable 3D Wall Switches** (Sections 2, 4, 5, 6):
  - Physical 3D glass-bezel **Manual Wall Switch (`SW`)** + separate **ESP32-C3 Mini + SSR box** mounted inside every one of the 8 rooms.
  - Clicking any **`SW`** circle directly on the 3D wall flips that room's physical 2-Way Defiter switch immediately (works even when **Home Server + ESP32** is OFF!).
  - Star-topology Wi-Fi lines connecting the central **Home Assistant Server** to all 8 room ESP32-C3 boxes, with animated glowing signal pulses on every action.
- **Interactive Control Panels** (Section 7):
  - `📱 Phone` — Mirrors the user's new Home Assistant per-room tab layout.
  - `🖥️ Tablet` — Whole-home wall panel control.
  - `📺 Smart TV` — Simulated live `CAM01` & `CAM02` CCTV feeds reacting to Living Room brightness + Cinema Mode.
  - `🎙️ Alexa` — 6 clickable voice commands with animated orb & response text.
  - `🔌 ESP32` — Live animated **2-Way Defiter (ديفيتير) + ESP32-C3 Mini + Solid-State Relay (SSR)** electrical schematic (`#circuitCanvas`), `Test Server OFF` fail-safe toggle, all 8 manual wall switches, and all 8 clickable room ESP32-C3 nodes (`8 / 8 Rooms`).
  - `🎥 Views` (Mobile tab) — Camera views, Smart Scenes, and live hardware metrics.
- **7-Step Guided Client Demo & Bilingual UI (`EN / عربي`)** (Sections 1 & 8):
  - One-click **Start Client Demo** button walks clients through overview, per-room ESP32+Defiter, Server-OFF fail-safe proof, Local LAN offline proof, Wall Tablet, Smart TV/Cinema Mode, and Alexa voice control, with English & Arabic (`RTL`) support.
- **Full Mobile / Tablet / Laptop Responsiveness**:
  - Desktop (`> 900px`): Side-by-side left sidebar + 3D canvas + right 5-tab controller.
  - Mobile / Tablet (`<= 900px`): Single-row compact top bar + `⚙️` settings drawer, collapsed 6-tab bottom dock (`Phone`, `Tablet`, `Smart TV`, `Alexa`, `ESP32`, `Views`) that expands into a slide-up bottom sheet, automatic camera vertical re-framing when the sheet opens, 1-finger orbit (`touch-action: none`), and **2-finger pinch-to-zoom**.

---

## 6. Code Map Inside `index.html`

1. **CSS & Responsive Media Queries** (lines ~8–226): Theme tokens, glassmorphism panels, and `@media (max-width: 900px)` native mobile bottom-sheet styles.
2. **HTML Shell** (lines ~228–316): `#viewport` (`#glCanvas` + `#hudCanvas`), `#topbar`, `#leftPanel`, `#rightPanel` (with `#sheetHandle`), and `#bottomBar`.
3. **Section 1 — Translations & `ROOMS` / `NODES` Data**: `I18N` (`en`/`ar`), all 8 rooms (coordinates, bounds, `wallSwitchPos`, `espPos`, `relays`), and hardware coordinates.
4. **Section 2 — Control & 2-Way Defiter XOR Logic**: `smartControlRelay`, `flipManualWallSwitch`, `triggerSmartSignal`, `setRoomAll`, `toggleRelay`, `applyScene`.
5. **Section 3 — WebGL1 Renderer & Shaders**: `VS_SRC`, `FS_SRC`, `buildCubeMesh`, `buildCylinderMesh`, `buildSphereMesh`, `updateDynamicScreenTextures`.
6. **Section 4 — 3D Scene Builder (`buildApartment`)**: Floors, walls, curtains, furniture, chandeliers, fixtures, wall switches, and per-room ESP32-C3 boxes.
7. **Section 5 — Camera & Touch/Mouse Controls**: `CAM_PRESETS`, `getResponsivePreset`, `setMobileSheet`, multi-touch orbit + pinch-to-zoom, and `handleCanvasClick` (3D `SW` hit testing + room picking).
8. **Section 6 — Render Loop (`frame` & `renderHUD`)**: Dynamic lighting, volumetric glow halos, star-topology Wi-Fi lines, animated pulses, clickable `SW` wall buttons, and toggleable labels.
9. **Section 7 — Circuit Canvas & Device Panels**: `renderDefiterCircuit`, `renderPhoneUI`, `renderTabletUI`, `renderTVUI`, `renderAlexaUI`, `renderHardwareUI`, `renderMobileViewsUI`.
10. **Section 8 & 9 — 7-Step Client Demo & Global UI Sync**: `DEMO_STEPS`, `toggleDemo`, `updateUI`, `applyLanguage`.

---

## 7. Important Rules & User Preferences

- **Keep `index.html` 100% offline & self-contained**: Do NOT add external CDN `<script>` tags (like Three.js CDN or Google Fonts) because the simulation must work offline at client sites.
- **No generated/uploaded images in Home Assistant**: The user wants to upload their own room cover photos later.
- **Safety on live Home Assistant**: If ever accessing the user's real Home Assistant (`http://homeassistant.local:8123`), **NEVER click relay tiles or All On / All Off / Toggle All** — they switch real physical lights in the user's house.
- **Always verify both Desktop (`1280×800`) and Mobile (`390×844`)** after UI changes before pushing to `main` (which auto-deploys to GitHub Pages).

---

## 8. Natural Next Improvements (If User Requests)

- Add user's **company branding** (brand name, logo, WhatsApp/phone contact button, QR code for marketing presentations).
- Add additional smart home devices to the 3D simulation (e.g., **Smart AC / Thermostat**, **Motorized Curtains** opening/closing in 3D, **Smart Door Lock**, **Motion/Door Sensors**, **Energy/Wattage Monitor**).
- Customize room dimensions/layout to match a specific client's apartment blueprint.
- Add real sound effects or optional Web Speech API voice narration during the 7-step client demo.
- Upload the user's real room photos into the Home Assistant Cover slots once the user provides them.
