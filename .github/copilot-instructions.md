# DMC3 Crimson: AI Coding Instructions

## Project Overview
**DMC3 Crimson** is a game mod for Devil May Cry 3 (HD Collection). It overhauls gameplay with multiplayer, high frame-rate support, new moves, QoL improvements, and visual/audio enhancements. The mod is a **game process injector** built in C++20 using **Microsoft Detours** for hooking game functions.

## Architecture

### Injection & Initialization Flow
- **Entry point**: Proxy DLL `dinput8.dll` loaded by Windows loader (placed in game folder; Windows prefers local DLLs).
- **dinput8.cpp** (proxy): Exports `DirectInput8Create`, loads real system `dinput8.dll`, and calls `LoadLibraryA("Crimson.dll")` to inject the runtime.
- **Crimson.cpp** (`Crimson.dll` main): `DllMain` initializes memory, config, detours, sound, graphics, UI, and input systems.
- See `system.md` for detailed proxy + trampoline semantics.

### Major Component Boundaries
| Component | Purpose | Key Files |
|-----------|---------|-----------|
| **Detours & Hooks** | Redirect game functions; preserve originals via trampolines | `CrimsonDetours.hpp/cpp`, `Utility/Detour.cpp` |
| **Gameplay** | Action/state changes, inertia, mobility, skill tweaks | `CrimsonGameplay.hpp/cpp`, `Actor.hpp/cpp` |
| **Input** | DirectInput polling, button mapping, device handling | `DMC3Input.hpp/cpp`, `Core/Input.cpp` |
| **Graphics & Camera** | DirectX11, HUD rendering, multiplayer camera | `Graphics.hpp/cpp`, `Camera.hpp/cpp`, `CrimsonGUI.cpp` |
| **Audio** | FMOD integration, style announcer, SFX relocation | `FMOD.hpp/cpp`, `Sound.hpp/cpp`, `SoundRelocations.cpp` |
| **Config & UI** | JSON-based settings, in-game menu (ImGui) | `Config.cpp`, `CrimsonGameModes.cpp`, `UI/WeaponWheel.hpp` |
| **File I/O & Assets** | HUD loading, save syncing, preset management | `File.hpp/cpp`, `CrimsonFileHandling.cpp` |

### Memory & Addressing
- Game is patched at specific hardcoded addresses (listed in `dinput8.cpp::s_CrimsonOffsets`).
- `Core/Core.hpp` & `Memory.hpp` provide memory access, protection, and backup utilities.
- `Utility/Address.cpp` resolves runtime addresses relative to game base.

## Conventions & Patterns

### Detour Installation
```cpp
// Pattern: hook game function, call original via trampoline when needed
void MyGameplayDetour(byte8* actorBaseAddr) {
    // 1. Read/modify actor state BEFORE calling original
    auto& actor = *reinterpret_cast<ActorBase*>(actorBaseAddr);
    
    // 2. Call original function (preserves behavior)
    my_Detour.Trampoline<decltype(OriginalFunc)>(args);
    
    // 3. Apply post-processing (your custom logic runs after original finishes)
    actor.someField = newValue;
}
```
See `CrimsonGameplay.cpp` for ~40+ gameplay detour examples.

### Per-Frame Tick Hook
Most gameplay changes occur in per-frame detours:
- `CrimsonOnTick.cpp`: Main tick entry point, calls gameplay controllers.
- Many gameplay functions run once per frame to continuously update state.
- **Key insight**: Avoid calling the original if you fully replace behavior; otherwise call it and apply corrections afterwards.

### Configuration & Game Modes
- Config stored as JSON in `%appdata%/DMC3Crimson/`.
- **Game Modes** are presets that toggle groups of gameplay options (e.g., "DMC4 Mobility Mode").
- `CrimsonGameModes.cpp` manages preset application; use `Vars.hpp` for global toggles and cached values.

### Actor & Action System
- Actors have `action`, `nextAction`, `actionData` fields that define behavior.
- Setting `actor->action = ACTION_ID` in a tick detour queues a new action.
- Actor "type" (Dante, Vergil, etc.) determines behavior; detours often read `actor->type` to apply character-specific logic.

### Memory Safety
- Use `memoryData` (preallocated 64MB buffer) for custom state to avoid heap fragmentation.
- Backup/restore game state with `backupHelper` for reversible changes.
- Always zero-initialize and bounds-check custom data structures.

## Building & Deployment

### Build Environment
- **Generator**: Visual Studio 17 2022 (x64)
- **C++ Standard**: C++20
- **Configuration**: Debug or Release
- **Output**: `build/bin/{Debug,Release}/Crimson.dll` and proxy `dinput8.dll`

### Build via VS2022
```bash
.\VS2022x64.bat  # Convenience script that runs cmake + build
```
Or manually:
```bash
cmake -G "Visual Studio 17 2022" -A x64 -B build
cmake --build build --config Release
```

### Deployment
- Copy `Crimson.dll` and `dinput8.dll` to the game folder (usually `DMC3HD_GAME/`).
- Config and save data stored in `%appdata%/DMC3Crimson/`.
- HUD assets copied on first load via `CrimsonFiles::CopyHUDtoGame()`.

## Key Dependencies
- **Microsoft Detours**: Hooking mechanism (in `ThirdParty/Detours/`).
- **ImGui**: In-game UI menus.
- **FMOD**: Audio engine.
- **RapidJSON**: Config parsing.
- **SDL2**: Input abstraction.
- **GLM**: Math library.
- **libzip**: Archive handling.
- **OpenSSL & CURL**: Web API calls (multiplayer backend, telemetry).

## When Adding Features

1. **Hooking a game function**: Create a new detour in `CrimsonDetours.hpp`, implement in a `.cpp` file, register in `CrimsonDetours::InitDetours()` (see `Crimson.cpp` line 274–280).

2. **Adding gameplay behavior**: Create a function in `CrimsonGameplay.cpp` that reads actor state, optionally calls the original, and applies your changes. Hook into per-frame tick.

3. **New config option**: Add field to `CrimsonConfig.hpp` struct, update JSON serialization in `CrimsonConfig.cpp`, add UI toggle in `CrimsonGUI.cpp`.

4. **Character-specific logic**: Use `actor->type` or `actor->characterType` to branch; see `ImprovedCancelsDanteController()` vs `DarkslayerCancelsVergilController()` pattern.

5. **Memory state**: Store custom data in `memoryData` buffer or as a global in `Vars.cpp`; initialize in `DllMain` or during `CrimsonOnTick`.

## Testing & Debugging

- **Debug console**: Enabled in `DllMain` for Debug builds; logs to `logs/Crimson.txt`.
- **Frame stepping**: Detours are called once per game frame; use conditional breakpoints on frame counter.
- **State inspection**: Use crash dump files (`logs/CrimsonCrash.dmp`) and `InstallCrashHandler()` for post-mortem analysis.

## References
- [system.md](system.md) — Detailed proxy DLL injection and trampoline semantics.
- [Detours docs](ThirdParty/Detours/Detours/src/detours.cpp) — Instruction relocation and trampoline construction.
- Example gameplay changes: `CrimsonGameplay.cpp` (inertia, mobility, action tweaks).
