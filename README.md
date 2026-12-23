# Pulse Protocol
 
![Main menu](main-menu.png)
 
A rhythm-action combat game set in a cyberworld, running on our own C++ engine
(PulseEngine) and level editor (PulseEditor). DigiPen team project, team of 8,
Sep 2025 to Apr 2026. 
 
You play a cyborg who fights with music. Each enemy has a weakness combo, and you
have to hit it with W, A, S and D on the beat (120 BPM). Every hit is judged
Perfect, Good or Miss.
 
![Gameplay](gameplay.gif)
 
*The level editor (PulseEditor), with the scene hierarchy and entity inspector:*
 
![Editor](editor.png)
 
## My role
 
I was Tech Lead for all of the project, then co-Product Manager from January onwards.
I was also the team's Engine Champion. I had the second most commits on the team (298 of 1,595).
 
I built the ECS and taught the whole team how to use it, along with the .NET
scripting API I wrote on top of it. When we needed a new feature, I planned it,
handed it to the right person or built it myself. Most of those landed on the
scripting and API side.
 
I was the team's main debugger too. Merge conflicts, memory leaks, broken builds
and script errors usually ended up with me.
 
As lead I ran weekly check-ins in person and on Discord, and kept a list of who
was on what and what was still missing. I set up prof consultations and checked
our final milestone against the rubric so nothing got left out.
 
I learned a lot on this project. The part I'm proudest of is making the engine
fully dynamic. Game names, file paths and the build all come from config files
instead of being hardcoded, so the editor can switch between games without
anyone touching the code.
 
## What I built
 
- The core ECS, plus the scene manager and entity factory with JSON save and load
- The C# scripting pipeline, a C++ to C++/CLI to C# bridge so gameplay runs in C#
- Hot reload, so scripts recompile and swap in while the editor is running
- The script API teammates used from C# for scenes, spawning, timing, health and animation
- Editor game switching and a CMake build that downloads .NET by itself
- Gameplay work, including the loading screen, cheat codes and per-enemy attack VFX
 
<details>
<summary>Full breakdown of my work</summary>
 
### Core ECS, scene system and entity factory
 
- Registered components, systems and system signatures in `CoreEngine`
- `SceneManager` to load, save and unload scenes from JSON, with entity ownership
  tracking and button re-registration per scene
- `Factory` to spawn entities from JSON prefabs, create default editor entities,
  export prefabs and delete entities cleanly
- `LogicSystem` and the `IScript` interface (Init, Update, Exit), with a
  string-to-script registry that later became the hook for C# scripts
- Fixed a crash when entities got deleted mid-update by copying the entity list
  before iterating
 
### C# scripting through a C++/CLI bridge
 
- Compared Lua, C++ hot reload, Mono and .NET before picking .NET, and wrote the
  technical design doc for it
- Built the bridge so native C++ can find, attach and update C# scripts per entity
- Wrote the managed `Script` base class every C# gameplay script inherits from
- Exposed the transform component to C# as the first proof it worked
 
### Hot reload and the script API
 
- Live script recompile with a DLL swap while the editor is running
- Managed APIs for teammates to use from C#: scene loading, entity create and
  delete, delta time, health and animation
- Example scripts and an API guide so the rest of the team could pick it up
 
### Editor and build pipeline
 
- Switch which game the editor is working on, backed by `ActiveGame.json`
- New games get their own C# project and entry point when created
- Dynamic CMake that reads the active game, builds only that game and downloads
  the .NET runtime by itself
- Release packaging that copies shaders, the scripts DLL and the MSVC runtime
  next to the game exe
- Engine and game names read from config across the editor and renderer
 
### Gameplay and content
 
- How-to-play screen, loading screen scene and a reusable loading screen prefab
- Cheat codes for level skipping, invincibility, instant kills and clearing waves
- Enemy containers per level, hero attack animations and slash VFX per enemy type
- Moved assets over to the asset manager's registry instead of file paths
- Made the audio follow the music track position instead of delta time, to fix
  rhythm sync
- Fixed enemy spawning and cutscene bugs, and resized every spritesheet over 4K
 
</details>
 
## Built with
 
C++, C++/CLI, C# (.NET 8), OpenGL, ImGui, RapidJSON, FMOD, CMake
 
## How to run
 
You need Visual Studio 2022 (with the .NET desktop and C++/CLI workloads),
CMake 3.15+ and the .NET 8 SDK. Then from the `BaseEngine` folder:
 
```
run.bat protocol Release
run.bat editor Release
```
 
The first runs the game and the second opens the editor.
 
## Cheat codes
 
Shift + 1, 2 or 3 skips to that level. I toggles invincibility, K kills the
current enemy and O clears the wave.
 
