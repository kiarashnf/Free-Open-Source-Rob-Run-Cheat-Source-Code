# NF TEAM

**Modular, open-source game cheat framework and memory manipulation suite.**

NF TEAM is a C++20 framework designed for internal and external game hacking, memory analysis, and anti-cheat research. It provides a clean, header-only SDK, a robust loader/injector pipeline, and a modular feature system for rapid deployment across various game engines.

## ⚠️ Operational Warning

- **Account Security:** This framework modifies game memory and injects code. Using it on any live, protected multiplayer environment carries a high risk of detection, account bans, and hardware ID (HWID) flags. 
- **Alt Accounts:** Never test this software on an account you are not willing to lose.
- **Anti-Cheat Interaction:** If you use the kernel-mode driver (`kdmapper`) or manual mapping modules, be aware that modern kernel-level anti-cheats (EAC, BattlEye, Vanguard) actively scan for these techniques.
- **No Liability:** The authors are not responsible for bans, system instability, or damage caused by compiled binaries generated from this source.

## Features

- **Rendering & UI:** ImGui menu with DirectX 11/12 and Vulkan hooks.
- **Memory & Offsets:** Signature scanning (AOB), pointer chain resolution, and a runtime offset dumper.
- **Injection Pipeline:** 
  - User-mode: `LoadLibrary`, `Manual Map`, `Thread Hijack`.
  - Kernel-mode: Driver mapping (BYOVD / `kdmapper` support).
- **Feature Modules:** 
  - Player ESP (Skeleton, Box, Health, Distance, Names).
  - Aimbot (Smoothing, FOV, Bone selection, Visibility checks).
  - Vehicle & Entity manipulation.
- **Evasion:** PEB unlinking, module cloaking, hook detection/unhooking.

## Project Structure

```text
NF_TEAM/
├── src/
│   ├── core/           # Framework entry, config parsing, logging
│   ├── features/       # ESP, Aimbot, Misc modules
│   ├── hooks/          # DX11/DX12 Present, WndProc, Game functions
│   ├── sdk/            # Game-specific SDKs and structures (UE4/UE5, CitizenFX, etc.)
│   └── utils/          # Memory wrappers, math, signature scanning
├── drivers/            # Kernel-mode drivers and mappers
├── loader/             # External injector and console
├── ext/                # Third-party dependencies (ImGui, MinHook, etc.)
└── README.md
