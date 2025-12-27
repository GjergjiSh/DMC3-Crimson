# System Architecture

## Overview

DMC3 Crimson uses a **dinput8 proxy DLL** injection pattern to load its runtime into the game process. When the game loads `dinput8.dll`, Windows' loader prioritizes DLLs in the game's folder, allowing the proxy to intercept the load. The proxy then loads the real system `dinput8.dll` and explicitly injects the mod's runtime DLL (`Crimson.dll`).

## Proxy DLL Injection Pattern

### Export Forwarding

The proxy DLL exports `DirectInput8Create` via linker pragma, making it transparent to the game. [src/dinput8.cpp](src/dinput8.cpp#L56-L66):

```cpp
namespace Hook::DI8 {

HRESULT DirectInput8Create(HINSTANCE hinst, DWORD dwVersion, const IID& riidltf, LPVOID* ppvOut, LPUNKNOWN punkOuter) {
#pragma comment(linker, "/EXPORT:DirectInput8Create=" DECORATED_FUNCTION_NAME)

    InitLog("logs", "Crash.txt");
    InstallCrashHandler(".\\logs\\CrimsonCrash.dmp");
    ...
```

### Loading Real System DLL

The proxy loads the actual `dinput8.dll` from the Windows system directory and caches the function pointer. [src/dinput8.cpp](src/dinput8.cpp#L92-L100):

```cpp
GetSystemDirectoryA(directory, sizeof(directory));
snprintf(location, sizeof(location), "%s\\%s", directory, libName);
auto lib = LoadLibraryA(location);
if (!lib) { Log("LoadLibraryA failed. %s %X", location, error); return; }

// DirectInput8Create
auto funcAddr = GetProcAddress(lib, "DirectInput8Create");
::Base::DI8::DirectInput8Create = reinterpret_cast<::DI8::DirectInput8Create_t>(funcAddr);
```

### Runtime Injection

The proxy explicitly injects `Crimson.dll` by enumerating the running process and calling `LoadLibraryA()`. [src/dinput8.cpp](src/dinput8.cpp#L232-L248):

```cpp
for_all(index, countof(names)) {
    auto appName = names[index][0];
    auto libName = names[index][1];
    if (strncmp(me32.szModule, appName, sizeof(appName)) == 0) {
        SetLastError(0);
        auto lib = LoadLibraryA(libName);
        if (!lib) { error = GetLastError(); Log("LoadLibraryA failed. %s %X", libName, error); }
        return;
    }
}
```

### Initialization Sequence

The proxy's `DllMain` on `DLL_PROCESS_ATTACH` executes the initialization chain. [src/dinput8.cpp](src/dinput8.cpp#L261-L274):

1. `DllMain()` → `Init()` → Loads real `dinput8.dll` from system directory
2. `DllMain()` → `Load()` → Injects `Crimson.dll` via `LoadLibraryA()`
3. `Crimson.dll`'s own `DllMain()` initializes the mod runtime

The actual mod initialization occurs in `Crimson.dll`'s `DllMain()`. [src/Crimson.cpp](src/Crimson.cpp#L45-L120):

```cpp
uint32 DllMain(HINSTANCE instance, uint32 reason, LPVOID reserved) {
    if (reason == DLL_PROCESS_ATTACH) {
        InitLog("logs", "Crimson.txt");
        Log("Session started.");

        // Initialize memory systems
        if (!Core_Memory_Init()) { /* ... */ return 0; }
        if (!memoryData.InitData(64 * 1024 * 1024)) { /* ... */ return 0; }
        
        // Initialize config, detours, graphics, audio, etc.
        InitConfig();
        LoadConfig();
        // ... more initialization ...
        
        CrimsonDetours::InitDetours();  // Install all hooks
```

### Why This Approach Is Reliable

- **Transparent to game**: The proxy preserves the expected export, forwarding calls to the real system function pointer.
- **Isolated runtime**: The actual mod lives in a separate DLL, simplifying maintenance and unloading.
- **Loader precedence**: Windows' DLL search prioritizes the game folder, ensuring the proxy loads before the system DLL.

## Trampoline and Detour Semantics

### Overview

The project uses Microsoft Detours (wrapped by `Utility::Detour_t`) to redirect game functions while preserving callable trampolines to the original code. A trampoline contains the overwritten original bytes and jumps back to the continuation of the original function.

### Detour Installation

The wrapper calls `DetourAttach()` and stores a callable trampoline pointer. [src/Utility/Detour.cpp](src/Utility/Detour.cpp#L60-L76):

```cpp
m_Trampoline = m_Target;
if (auto status = DetourAttach(&m_Trampoline.As<LPVOID>(), m_Destination.As<LPVOID>()); status != NO_ERROR) {
    // Handle error
}
```

### How Trampolines Work

1. Detours replaces the first few bytes of the target function with a jump to the hook.
2. The overwritten bytes are copied into a nearby allocated buffer (the trampoline).
3. The trampoline appends a jump to the original function's continuation (original + N bytes).
4. Code can call the trampoline to execute the original behavior as if unhooked.

### Calling the Original vs. Replacement

**Calling the trampoline is safe when:**
- The hook only reads state or performs side effects (logging, VFX, UI).
- The hook doesn't modify memory that the original function will overwrite.

**Calling the trampoline may cause issues when:**
- The hook modifies state that the original function also writes to.
- The original code's writes will overwrite the hook's modifications.

**Strategies for state modification:**

1. **Post-processing**: Call the trampoline first, then apply your modifications after.
2. **Pre-modification**: Modify state before calling the trampoline such that the original code reads your modified values.
3. **Full replacement**: Skip the trampoline and implement the entire behavior in your hook (higher maintenance cost).

### Common Pattern in This Project

The typical pattern is to install many small targeted hooks and run micro-controllers at well-chosen points (e.g., per-frame tick). See [src/Crimson.cpp](src/Crimson.cpp#L270-L280) for detour registration.

Many gameplay changes write to actor/state structures that the engine later reads. For example:

```cpp
// In a per-frame tick detour:
actor->action = NEW_ACTION_ID;  // Set next action for engine to consume

// Or call original first, then correct state:
my_Detour.Trampoline<decltype(OriginalFunc)>(args);  // Run original
actor->someField = correctedValue;  // Correct afterward
```

### References

- [src/dinput8.cpp](src/dinput8.cpp#L232-L248) — Injection point and proxy DllMain
- [src/Crimson.cpp](src/Crimson.cpp#L45-L120) — Crimson.dll initialization and detour setup
- [src/Utility/Detour.cpp](src/Utility/Detour.cpp#L60-L76) — Detour wrapper implementation
- [ThirdParty/Detours/Detours/src/detours.cpp](ThirdParty/Detours/Detours/src/detours.cpp#L200-L340) — Detours library internals

## Trampoline and Detour Semantics

### Overview

The project uses Microsoft Detours (wrapped by `Utility::Detour_t`) to redirect game functions while preserving callable trampolines to the original code. A trampoline contains the overwritten original bytes and jumps back to the continuation of the original function.

### Detour Installation

The wrapper calls `DetourAttach()` and stores a callable trampoline pointer. [src/Utility/Detour.cpp](src/Utility/Detour.cpp#L60-L76):

```cpp
m_Trampoline = m_Target;
if (auto status = DetourAttach(&m_Trampoline.As<LPVOID>(), m_Destination.As<LPVOID>()); status != NO_ERROR) {
    // Handle error
}
```

### How Trampolines Work

1. Detours replaces the first few bytes of the target function with a jump to the hook.
2. The overwritten bytes are copied into a nearby allocated buffer (the trampoline).
3. The trampoline appends a jump to the original function's continuation (original + N bytes).
4. Code can call the trampoline to execute the original behavior as if unhooked.

### Calling the Original vs. Replacement

**Calling the trampoline is safe when:**
- The hook only reads state or performs side effects (logging, VFX, UI).
- The hook doesn't modify memory that the original function will overwrite.

**Calling the trampoline may cause issues when:**
- The hook modifies state that the original function also writes to.
- The original code's writes will overwrite the hook's modifications.

**Strategies for state modification:**

1. **Post-processing**: Call the trampoline first, then apply your modifications after.
2. **Pre-modification**: Modify state before calling the trampoline such that the original code reads your modified values.
3. **Full replacement**: Skip the trampoline and implement the entire behavior in your hook (higher maintenance cost).

### Common Pattern in This Project

The typical pattern is to install many small targeted hooks and run micro-controllers at well-chosen points (e.g., per-frame tick). See [src/Crimson.cpp](src/Crimson.cpp#L270-L280) for detour registration.

Many gameplay changes write to actor/state structures that the engine later reads. For example:

```cpp
// In a per-frame tick detour:
actor->action = NEW_ACTION_ID;  // Set next action for engine to consume

// Or call original first, then correct state:
my_Detour.Trampoline<decltype(OriginalFunc)>(args);  // Run original
actor->someField = correctedValue;  // Correct afterward
```

### References

- [src/dinput8.cpp](src/dinput8.cpp#L232-L248) — Injection point and proxy DllMain
- [src/Crimson.cpp](src/Crimson.cpp#L45-L120) — Crimson.dll initialization and detour setup
- [src/Utility/Detour.cpp](src/Utility/Detour.cpp#L60-L76) — Detour wrapper implementation
- [ThirdParty/Detours/Detours/src/detours.cpp](ThirdParty/Detours/Detours/src/detours.cpp#L200-L340) — Detours library internals
