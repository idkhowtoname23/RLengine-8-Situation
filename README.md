# RLengine 8.0 — Current Development Situation

> **Status:** Active Internal Alpha / Editor & Rendering Modernization (Pre-Release)  
> **Updated:** December 25, 2026  
> **Target Platform:** Windows x64 (C++23, CMake, MSVC)  
> **Primary Backends:** DirectX 12 (Primary) + DirectX 11 (Fallback / Legacy / Wine) + Vulkan 1.3 RHI

---

## Editor Preview (Current Build)

![RLengine 8.0 Editor Preview](media/rlengine8_editor_preview.png)

---

## Executive Summary

**RLengine 8.0** has completed its architectural migration into a new clean codebase (`RLengine 8`) and now has a **working, verified 3D engine core + full Blender-style Editor**. DirectX 12 and Vulkan 1.3 automated smoke tests pass cleanly (`BUILD=0`, `SMOKE_DX12=0`, `SMOKE_VK=0`), with DirectX 11 available as legacy fallback.

The engine is currently at the **Feature-Rich Internal Alpha / Pre-Release** stage: core systems, editor workspaces, procedural 3D world generation, Lua entity scripting, built-in sub-engines, and C-ABI foundations are implemented and running live, alongside the Rust SDK (`rlengine_rs`), Vulkan 1.3 RHI (passing automated smoke tests), `AISolver` sub-engine, startup splash screen, 7-language main UI, and live-measured DX12 benchmarks. See [RLengine-8-status](https://github.com/idkhowtoname23/RLengine-8-status) for the full current status.

---

## What Is Already Implemented & Verified

### 1. Blender-Style 3D Editor
- **6 Working Workspaces:**
  - **Layout:** Standard scene editing with Outliner, Inspector, Content Browser, Timeline, Status Bar, and 3D Viewport.
  - **Modeling:** Automatically switches to `Edit Mode` and opens **Modeling Studio 8.0** (procedural builders: `Cube`, `Sphere`, `Plane`, `Stairs (5x)`, `Arch Gate`, `Pillar Row (4x)`; mesh/transform ops: `Snap Y=0`, `Center XZ`, `Mirror X/Z`, `Wireframe`; `Linear Array Modifier`; **Laser Plane Cut / Mesh Slicer** splitting meshes into two physical rigid bodies).
  - **Shading:** Switches viewport to `MaterialPreview` and opens **Shading & Material Node Studio 8.0** (interactive **Material Node Graph** with draggable nodes & Bezier wires, 1-click PBR presets: `Chrome`, `Gold`, `Matte Plastic`, `Cyber Neon`, `Obsidian`, `Emerald`, `Copper`, `Stone`; live Principled BSDF parameters; World Lighting & Post-FX presets).
  - **Animation:** Opens **Animation & Keyframe Studio 8.0** with a real-time **Keyframe Track Animator** (insert/jump/clear keyframes, smooth interpolation of `Position`, `Rotation`, `Scale` during playback) plus `SkinnedMeshComponent` & 2-Bone IK controls.
  - **Scripting:** Full **Lua Script Studio 8.0** with multi-line editor, live buffer execution, `Save & Attach to Selected`, and OOP templates (`Rotator`, `PulseLight`, `OrbitMotion`, `HelloRL8`).
  - **Diagnostics:** **Hardware Diagnostics & Profiler 8.0** with 120-frame FPS/FrameTime graphs, Avg FPS, 1% Low FPS, Min/Max ms, `MemoryStats` telemetry, GPU info, SubEngine toggles/UI, and dynamic DLL/`cdylib` module loader.
- **3D Viewport Enhancements:**
  - Dynamic `Y=0` 3D floor grid (`ViewportGrid3D`) aligned to full swapchain projection, `X`/`Z` axes, 3D selection bounding box, Light/Camera markers, 3D Compass Gizmo, Transform Gizmos (`G`/`R`/`S`), and quick camera views (`Top`, `Front`, `Persp`, `Focus [F]`).
- **Workflow Tools:**
  - **Command Palette (`Ctrl+P`)** for instant commands, workspace/theme switching, spawning, and entity search.
  - **Scene Templates Gallery (`File -> New From Template`)**: `Empty 3D`, `Alpine Mountains + Player`, `Cyber City Showcase`, `AI Boids Arena`, `Physics & Ragdoll Sandbox`.
  - **VFX & Particle Studio 8.0**, **Physics/Light Debug Wireframes**, **Prefab System (`.rlprefab`)**, **Undo/Redo (`CommandHistory`)**, and **Standalone Game Exporter**.

### 2. Rendering, Ray/Path Tracing & GPU Compute
- **Procedural Atmospheric Skybox (`skybox.hlsl`):** Horizon-to-zenith atmospheric scattering, sun disc, sunset glow, and night stars synced with `WorldEnvironment`.
- **Gerstner Waves Water (`water.hlsl`):** 4-wave Gerstner displacement on `64×64` `WaterGrid`, analytical normals, Schlick Fresnel, sun specular, and wave-crest foam.
- **GPU Compute Particles (500,000 Particles):** Compute shader + `ExecuteIndirect` (`DrawInstancedIndirect`) weather simulation (`Snow 500k`, `Cyber Rain`, `Sparks`).
- **Path Tracer 8.0 (CPU Ray & Path Tracing):** Multi-threaded progressive path tracer with **Two-Level BVH (TLAS + BLAS)**, diffuse/glossy/metallic bounces, shadow rays, ACES tone mapping, PPM export, and `rl_raytrace_scene_ray` C-ABI.
- **AI Boids 10k:** `BoidsSolver` accelerated with a **3D Spatial Hash Grid** supporting up to 10,000 boids in real time.

### 3. Procedural World Generator 8.0
- **Continuous 3D Terrain Mesh (`80×80` vertices)** via `Mesh::CreateFromData` using Domain-Warped Ridged Multifractal + FBM noise, central-difference 3D normals, slope/height-aware vertex colors, and reflective `WaterSurface`.
- **4 Biomes:** `Alpine Mountains`, `Cyber City` (multi-tier neon towers, roads, `PointLight` street lamps), `Alien Archipelago` (tilted glowing crystal clusters), and `Floating Islands`.
- **Safe GPU Resource Retention:** Deferred GPU mesh retention (`RetainMeshSafe`) prevents DirectX 12 use-after-free crashes when regenerating or clearing worlds.
- **Auto-Frame Camera**, optional static physics colliders, biome sky/fog presets, and 1-click world clearing.

### 4. Engine Core, Scripting & Sub-Engines
- **ECS & Serialization:** Sparse-set ECS, JSON & Binary (v5) scene serialization, `PrefabSystem`.
- **Physics & Audio:** RigidBody (`Static`/`Dynamic`/`Kinematic`), Box/Sphere/Capsule colliders, Distance/Hinge/Fixed joints, Ragdoll chains, Raycast, and 3D Spatial Audio (`miniaudio`).
- **Lua 5.4 Entity Scripting:** `ScriptComponent` with `OnStart(self)` / `OnUpdate(self, dt)` executing live in both DX12 and DX11 simulation loops.
- **8 Built-in Sub-Engines:** `DayNightCycle`, `WindField`, `AutoLODDistance`, `TurntableShowcase`, `WatchdogTelemetry`, `AutoLODCulling` (`8.0.0`), `WaypointAI` (`8.0.0`), `CameraShake` (`8.0.0`).
- **Extended C-ABI (`RLengineCAPI`):** Entity creation/destruction/duplication/lookup, transforms (`position`, `rotation`, `scale`), `color`, `mesh`, `rigidbody`, `raycast`, `subengine` control, and procedural world generation (`rl_scene_generate_world`, `rl_scene_clear_generated_worlds`).

---

## What Remains for Full RLengine 8.0 Release

1. **Bug Fixes & Stability Polish:** Addressing remaining edge-case bugs across the editor, rendering, and gameplay workflows.
2. **Procedural World Generation Polish:** Further improving biome variety, terrain/prop placement, and overall visual quality.
3. **Remaining UI Localization:** Translating secondary sub-menus, popups, and studio panels beyond the 7-language main editor screen (`EN`, `RU`, `DE`, `ES`, `FR`, `JA`, `ZH`).
4. **Full Public Release Packaging:** Final release-only build packaging (no full alpha builds planned; see [RLengine-8-Demo](https://github.com/idkhowtoname23/RLengine-8-Demo) for a possible trimmed demo).
5. **And Much More:** Additional rendering, editor, tooling, and engine capabilities are planned and will be added on the road to the full RLengine 8.0 release.
