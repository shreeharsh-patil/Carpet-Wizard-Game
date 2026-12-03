<div align="center">

# 🪄 Magic Carpet Wizard — Skies of the Mirage

### Endless 3D Curved-World Arcade Flight Simulator, 90 Hz Fixed-Step Aerodynamic Engine & Screen-Space Cel-Shaded VFX Pipeline

**Magic Carpet Wizard: Skies of the Mirage** is a high-speed 3D flight combat arcade game set across a procedural curved world ($R = 680\text{ m}$). Engineered and crafted using **ChatGPT 6 Astra**, the engine renders procedurally synthesized low-poly architectures, swept-volume collision meshes, responsive flight dynamics (reaching $102\text{ m/s}$ in Skyfire boost), physics-driven spellcasting, and hot-seat asynchronous ghost racing with Three.js, WebGL 2, and Vite without external asset dependencies.

<p align="center">
  <img src="https://img.shields.io/badge/Engineered_With-ChatGPT_6_Astra-10A37F?style=for-the-badge&logo=openai&logoColor=white" alt="ChatGPT 6 Astra" />
  <img src="https://img.shields.io/badge/Three.js-r170+-000000?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/WebGL_2.0-Custom_Toon_Pipeline-990000?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL 2" />
  <img src="https://img.shields.io/badge/Vite-6.x-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/JavaScript-ES2024_Native-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript ES2024" />
  <img src="https://img.shields.io/badge/Physics-90Hz_Fixed_Step-4479A1?style=for-the-badge" alt="90Hz Physics" />
  <img src="https://img.shields.io/badge/Audio-Web_Audio_API-F5A623?style=for-the-badge" alt="Web Audio API" />
</p>

<p align="center">
  <a href="https://github.com/shreeharsh-patil/Carpet-Wizard-Game/stargazers"><img alt="Stars" src="https://badgen.net/github/stars/shreeharsh-patil/Carpet-Wizard-Game?color=646CFF&icon=github"></a>
  <a href="https://github.com/shreeharsh-patil/Carpet-Wizard-Game/issues"><img alt="Issues" src="https://badgen.net/github/issues/shreeharsh-patil/Carpet-Wizard-Game?color=646CFF&icon=github"></a>
  <a href="LICENSE"><img alt="License" src="https://badgen.net/badge/license/MIT/646CFF"></a>
</p>

</div>

---

## 🏛️ Engine Architecture & Simulation Topology

Real-time flight simulation across a spherical, curved world requires decoupling visual frame rates from internal physics, collision detection, and projectile integration.

**Magic Carpet Wizard** implements a **90 Hz Fixed-Step Deterministic Subsystem**. While visual rendering uses browser-native `requestAnimationFrame` with interpolated camera damping, flight aerodynamics, projectile paths, and collision scans run on a fixed 90 Hz timestep with sub-step swept ray casting. This ensures zero phase-through tunneling at maximum velocity ($102\text{ m/s}$), continuous trajectory prediction, and deterministic race ghost recording.

```mermaid
graph TD
    subgraph Presentation["Presentation and Shader Pipeline"]
        A["🎨 Three.js WebGL 2 Compositor <br><i>(Screen-Space Ink Contours / Quantized Cel Bands)</i>"]
        B["✨ Particle Cloud Emitters <br><i>(384 Spark Pool / 100 Ambient Motes)</i>"]
        C["🔊 Dynamic Ambience and FX Engine <br><i>(Web Audio API / Slumbr Multi-Layer Bus)</i>"]
    end

    subgraph Kernel["Simulation Kernel (90 Hz Fixed Step)"]
        D["✈️ Flight Aerodynamics Core <br><i>(Ground Effect Skim / Skyfire Boost / Inertial Dampers)</i>"]
        E["💥 Swept Volume Collision Engine <br><i>(Sliding Boundary Plane Resolvers / Tunnel Meshes)</i>"]
        F["⚔️ Combat and Projectile Integrator <br><i>(Fireball / Chain Lightning / Wind Shockwave)</i>"]
    end

    subgraph WorldGen["World Generation and Game State"]
        G["🌍 Curved World Geometry Streamer <br><i>(R = 680 m Horizon / 7 Biome Chunks)</i>"]
        H["👻 Hot-Seat Ghost Telemetry Buffer <br><i>(Indexed Keyframe Stream / Split Times)</i>"]
        I["👹 AI Boss and Stalker State Machine <br><i>(Pursuit, Warning Rings and Volley Controllers)</i>"]
    end

    A <-->|Interpolated Transform State| D
    D <-->|Bounding Sweeps and Altitude Offset| E
    D <-->|Orientation and Trigger Feeds| F
    G -->|Stream Procedural Chunks| E
    F <-->|Hit Resolution and Health Signals| I
    D <-->|Record / Replay Flight Vectors| H
    F -->|Spawn Combat Lights and Sparks| B
    D -->|Drive Filter Cutoffs and Stereo Gains| C
    I -->|Drive Filter Cutoffs and Stereo Gains| C

    style A fill:#000000,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#F5A623,stroke:#c48010,stroke-width:2px,color:#fff
    style C fill:#4479A1,stroke:#2c5270,stroke-width:2px,color:#fff
    style D fill:#646CFF,stroke:#4b52cc,stroke-width:2px,color:#fff
    style E fill:#e74c3c,stroke:#c0392b,stroke-width:2px,color:#fff
    style F fill:#990000,stroke:#660000,stroke-width:2px,color:#fff
    style G fill:#339933,stroke:#236623,stroke-width:2px,color:#fff
    style H fill:#9b59b6,stroke:#8e44ad,stroke-width:2px,color:#fff
    style I fill:#f1c40f,stroke:#f39c12,stroke-width:2px,color:#333
```

> [!NOTE]
> **Zero External Assets**: All 3D models, architectural elements, terrain meshes, sand textures, and shader programs are procedurally generated in code during initialization, eliminating external asset loads and network fetch latencies.

---

### 🔄 90 Hz Aerodynamic & Combat Frame Step

The sequence blueprint below illustrates the sub-step execution loop executed 90 times per second to update positions, process collisions, and track races:

```mermaid
sequenceDiagram
    autonumber
    participant Engine as 90 Hz Fixed Engine
    participant Aero as Aerodynamic Integrator
    participant Swept as Collision Subsystem
    participant Combat as Weapon and Boss Controller
    participant Ghost as Race Ghost Ledger
    participant GPU as WebGL 2 Renderer

    Engine->>Aero: Integrate Flight Controls (Input, Ground Effect, Boost, Drag)
    Aero->>Aero: Compute Ground Skim (Under 3.5 m: +Speed / +Skyfire Regeneration)
    Aero->>Swept: Project Swept Ray and Bounding Prism
    
    alt Obstacle or Wall Collision
        Swept->>Swept: Calculate Sliding Vector Tangent to Triangle Mesh
        Swept-->>Aero: Correct Velocity and Apply Momentum Penalty
    else Open Corridor / Valid Safe Lane
        Swept-->>Aero: Confirm Unblocked Movement
    end

    Engine->>Combat: Advance Projectile Coordinates and Homing Rays
    Combat->>Combat: Check Spell Ingest (Fireball AOE, Chain Lightning, Wind Wave)
    Combat-->>Engine: Dispatch Particle Bursts and Score Multiplier Changes
    Engine->>Ghost: Log Transform Vector [Timestamp, x, y, z, pitch, yaw, roll]
    
    Note over Engine,GPU: End of Physics Tick -> Render Pass
    Engine->>GPU: Interpolate Render State and Draw Quantized Cel-Bands + Ink Contours
```

---

## 🛠️ Production Pipeline Implementation

| Pipeline Component | Technical Challenge | Engine Architecture Solution |
| --- | --- | --- |
| **🌍 Planet Horizon Curvature** | Creating an endless world without heavy level-of-detail (LOD) pop-in or horizon clipping. | Uses a procedural spherical projection matrix ($R = 680\text{ m}$) where terrain vertices curve down dynamically over distance with screen-space fog integration. |
| **🚀 High-Speed Collision Tunneling** | At maximum boost ($102\text{ m/s}$), discreet frame-based hitboxes pass through thin canyon walls. | Implements a continuous swept-prism algorithm running inside the 90 Hz sub-step loop, preventing boundary penetration while preserving velocity-aligned wall sliding. |
| **🎨 Stylized Cel-Shader Performance** | Running real-time post-processing outlines and multi-light toon shading on low-power iGPUs. | Combines directional sun and ambient fill into three pre-quantized shading bands via screen-space edge detection filters, capped at four draw calls per chunk. |
| **👻 Deterministic Ghost Racing** | Frame-rate drops cause playback drift between recorded ghost runs and real-time racers. | Records ghost runs against normalized tick counters and precise checkpoint splits, playing back positions via elapsed time interpolation independent of refresh rate. |

---

## 🎮 Flight Controls & Combat Spells

### Flight & Navigation Controls

| Command | Key / Input | In-Game Mechanic |
| --- | --- | --- |
| **Pitch Axis** | `W` / `S` (or `Up` / `Down`) | Smooth vertical climb and dive; dives add aerodynamic forward momentum. |
| **Yaw / Roll Axis** | `A` / `D` (or `Left` / `Right`) | High-response banking; reaches $>90\%$ target turn speed within 100 ms. |
| **Target & Cast** | `Mouse` + Hold `Left Click` | Casts active spell toward crosshair reticle; captures pointer on focus. |
| **Spell Cycle** | `1` / `2` / `3` or `Q` | Instantly switch between Fireball, Lightning, and Wind Blast. |
| **Barrel Roll** | `Space` (Tap above 4 m) | Performs a defensive roll; provides projectile invulnerability windows. |
| **Skyfire Boost** | Hold `Shift` | Consumes Skyfire gauge (25 min) to maintain speeds up to $102\text{ m/s}$. |
| **Restart / Retry** | `R` | Instantly restarts flight or race run while preserving saved local bests. |
| **Audio Toggle** | `M` | Mutes or unmutes dynamic environmental Slumbr ambience and sound FX. |

### Elemental Weapon Arsenal

```text
             ┌─────────────────┐
             │ 🔮 SPELL CASTER │
             └────────┬────────┘
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
┌──────────────┐┌──────────────┐┌──────────────┐
│  🔥 FIREBALL ││ ⚡ LIGHTNING ││ 💨 WIND BLAST│
├──────────────┤├──────────────┤├──────────────┤
│ Explodes on  ││ Instant hit  ││ Sweeps enemy │
│ contact with ││ ray that     ││ shots, push- │
│ AOE splash & ││ chains down- ││ backs targets│
│ lingering    ││ stream with  ││ & amplifies  │
│ burn tick.   ││ falloff.     ││ fire damage. │
└──────────────┘└──────────────┘└──────────────┘
```

- 🔥 **Fireball**: High-impact explosive orb that splashes adjacent enemies and inflicts burn over time.
- ⚡ **Chain Lightning**: Instant zero-travel-time arc that jumps between nearby hostile targets with diminishing damage falloff.
- 💨 **Wind Blast**: Sweeps away incoming enemy projectiles, shoves targets backward, and deals bonus stagger damage to burning targets.

---

> [!NOTE]
> Local development and static builds do not depend on GitHub Pages. In the last [Pages workflow](https://github.com/shreeharsh-patil/Carpet-Wizard-Game/actions/runs/34146387583), tests and build passed but the publish job could not find a configured Pages site. Use the local commands below; a live Pages deployment is not assumed.

## 🚀 Local Development & Build

### Prerequisites
- **Runtime Sandbox**: Node.js >= 22.0.0
- **Graphics Hardware**: Desktop WebGL 2 capable browser
- **Input Interfaces**: Standard Keyboard and Pointer Lock compatible Mouse

### Step-by-Step Local Initialization

1. **Repository Setup & Dependency Installation**
   ```sh
   # Clone the repository
   git clone https://github.com/shreeharsh-patil/Carpet-Wizard-Game.git
   cd Carpet-Wizard-Game

   # Install packages using clean dependency tree
   npm ci
   ```

2. **Execute Verification Test Suite**
   ```sh
   npm test
   ```
   > Test suite covers deterministic seeded world generation, 90 Hz aerodynamics, collision slide math, audio volume curves, and hot-seat race records.

3. **Start Local Development Server**
   ```sh
   npm run dev
   ```
   Live game engine available at `http://localhost:5173`.

4. **Compile Production Build**
   ```sh
   npm run build
   ```
   Production assets are bundled to the `dist/` directory, optimized for static CDN hosting and GitHub Pages.

---

## 📁 Repository Directory Architecture

```text
Carpet-Wizard-Game/
├─ public/                          (Static Audio Resources & Sound Data)
│  └─ audio/
│     ├─ effects/                   (Sample mappings and sound FX README)
│     └─ slumbr/                    (Multi-track ambient soundscape files)
├─ src/                             (Core Game Engine Architecture)
│  ├─ main.js                       (Initialization, WebGL render loop, input bindings)
│  ├─ game.js                       (Seeded world progression, flight physics, score state)
│  ├─ collision.js                  (90 Hz swept volume collision & obstacle sliding math)
│  ├─ landscape.js                  (Terrain elevations, tunnel meshes, and procedural ribs)
│  ├─ world.js                      (Procedural 3D model generation, chunk batching)
│  ├─ combat.js                     (Weapon profiles, modifier buffs, and boss behaviors)
│  ├─ battle.js                     (Entity management, projectile integration, loot spawns)
│  ├─ race.js                       (Rival Ghost Trials logic, splits, checkpoint timers)
│  ├─ race-view.js                  (Gate shaders and translucent opponent ghost mesh)
│  ├─ weather.js                    (Foliage wind vectors, sandstorms, particle budgets)
│  ├─ magic.js                      (Dynamic lights, rune auras, particle cloud pools)
│  ├─ toon.js                       (Quantized 3-band cel-shading & pigment materials)
│  ├─ ink.js                        (Screen-space contour passes with distance falloff)
│  ├─ effects.js                    (Procedural toon blood ribbons and impact sparks)
│  ├─ audio.js                      (User gesture unlocked audio bus & channel routing)
│  ├─ ambience.js                   (Slumbr environmental sound layering and filters)
│  └─ sample-effects.js             (16-voice pooled action sound player)
├─ tests/                           (Automated Verification Engine)
│  ├─ game.test.js                  (Determinism, progression balances, flight speeds)
│  ├─ collision.test.js             (Swept tunnel collisions, ceilings, wall sliding)
│  ├─ combat.test.js                (Spell combos, boss phases, projectile hits)
│  ├─ race.test.js                  (Course fairness, ghost serialization, split timing)
│  ├─ weather.test.js               (Cliff-skimming rails and particle budgets)
│  ├─ magic.test.js                 (Particle pools and dynamic light lifecycles)
│  ├─ world.test.js                 (Chunk allocations and spherical placement across 7 biomes)
│  └─ runtime.test.js               (Headless state machine and control integration tests)
├─ package.json                     (Vite build scripts and engine configurations)
└─ README.md                        (Unified platform documentation)
```

---

## ⚖️ Legal Guidelines & License

> [!WARNING]
> This platform is distributed under the terms of the MIT License. It is an independent open-source graphics and flight dynamics research project built for real-time web gaming and software portfolio evaluations. All geometric models, shaders, particle clouds, and game designs are generated in code; references to visual art directions serve only as aesthetic inspiration.

---

## 👤 Project Author & AI Engineering

- **Developed and Maintained by**: **Shreeharsh Patil**
- **AI Engineering & Generation Engine**: Built & Crafted with **ChatGPT 6 Astra**
- **Repository**: [https://github.com/shreeharsh-patil/Carpet-Wizard-Game](https://github.com/shreeharsh-patil/Carpet-Wizard-Game)
- **Email**: [shreeharsh.dev@gmail.com](mailto:shreeharsh.dev@gmail.com)
- **GitHub Profile**: [@shreeharsh-patil](https://github.com/shreeharsh-patil)
