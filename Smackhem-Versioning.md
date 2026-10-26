# Smackhem Versioning
Versioning rules. Loose versioning connected to feature milestones, until alpha. This will allow for more freedom in speedily bootstrapping the 3D and 2D engines.

- Major.Minor.Patch
  - x.x.x
  - Major denotes a major platform/engine release
  - Minor denotes new (usually breaking or semi-big) milestone features
  - Patch denotes minor fixes, text changes, and smaller features

## Version 0.5: Pre-alpha
All the free code I've written is "ours" until to this point. MIT license ends past this point. The devs need to feed their children.
"It's a game engine"

- No more code available to the public
- Downloadable tech demo available. If you reverse engineer it, that's silly. You have access to the code and the README, just clone/fork the repository and make you some assets and a 3D playground. A little bit of git know-how goes a long way.
- FFI bridge has been started
- Realistic major minor and patch update process is now implemented
- TBD

## Version 0.4: v1 Game Systems
- Skeleton stats
- Skeleton combat
- Skeleton enemy (not literal)
- Synchronous Pub / Sub event bus (for typescript, at least)
- Lighting overhaul. Shadows, clouds, colors, and fog.
- Audio System
- Functional scenes

## Version 0.3.1: World Boundaries, Lighting improvements, and Scene creation.
Simplified overview as of 0.3.1
```mermaid
flowchart TB
    Main["main.ts<br/>Entry Point"]

    subgraph Platform["Platform Layer"]
        WebBootstrap["webBootstrap.ts"]
        WebInput["WebInput"]
        WebClock["WebClock"]
        WebRenderer["WebGLRenderer"]
        DebugHUD["debugHUD.ts"]
    end

    subgraph Services["Service Interfaces"]
        Renderer["Renderer interface"]
        AssetLoader["AssetLoader / ChunkLoader"]
    end

    subgraph Core["Core — platform agnostic"]
        GameLoop["GameLoop<br/>simulation + orchestration"]
        Camera["Camera"]
        World["World"]
        Instance["Instance"]
        Collision["Collision"]
        Math["Math / Helpers"]
    end

    subgraph Data["Data"]
        ChunkData["Chunk JSON"]
    end

    Main --> WebBootstrap

    WebBootstrap --> WebInput
    WebBootstrap --> WebClock
    WebBootstrap --> WebRenderer
    WebBootstrap --> DebugHUD

    WebRenderer -. implements .-> Renderer
    WebBootstrap --> GameLoop
    WebBootstrap --> Renderer
    WebBootstrap --> AssetLoader

    GameLoop --> Camera
    GameLoop --> World
    GameLoop --> Instance
    GameLoop --> Collision
    GameLoop --> Renderer
    GameLoop --> DebugHUD
    GameLoop --> AssetLoader
    GameLoop --> Math

    AssetLoader --> ChunkData
    AssetLoader --> World

    World --> Collision
```
- BREAKING: Bounds have been removed from the map chunks' json format. Won't affect anything but will break earlier versions of code.
- Lighting effects updated. Celestial bodies are brighter and lighting blends. Quad Billboards are affected by directional lighting
- If connecting chunk does not exist, collision against an invisible wall will occur against edge
- If no chunk exists, wander an empty plane for eternity. Functionality remains, but we didn't lose it
- 2.5D sprites collide against 3D world objects
- 2.5D sprites collide against 3D world barrier (box)
- 'e' opens a Window that will eventually represent the 2D scene gameplay aspect. Dysfunctional, this was where I left off before taking half a year away from the code
- Various performance fixes and technical debt solutioning. Compilation speed cut down by ~50ms, was ~165ms and is now ~115ms (my machine only).
- Config updates to follow typescript's evolving preferences

Older Collision System Lived in the renderer

              World
                │
              meshes
                │
                ▼
            Renderer
                │
                │
        "Oh, I need collision?"
                │
                ▼
       inspect the mesh
                │
                ▼
         make an AABB

0.3.1 Collision system is dictated by the chunks instead.

                    Chunk
                 /         \
                /           \
           rendering      collision
              data           data
                │              │
                ▼              ▼
            Renderer      Collision System

## Version 0.3: Directional Lighting
- Directional lighting
- More geometric shapes and meshes
- 2D sprites
- Instances
- 2D Scenes

## Version 0.2: Playable! Kinda...

- Movement (wasd, arrow keys, and left control stick)
- A radius of 6 chunks load around the player load with a cube in the middle to add perspective 
- Chunks outside the radius unload

## Version 0.1.1: 3D Camera movement

- Can move the camera with mouse and controller
- Visible triangle moves/warps/moves out of view (second hurdle)

## Version 0.1.0: Scaffolding and render 3D environment

- Workflow designed in-code, gameloop -> core engine -> systems -> render/audio/input -> Platform logic
- A triangle renders via webGL (first hurdle)