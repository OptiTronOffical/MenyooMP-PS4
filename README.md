# MenyooMP for PS4 (GTA V `CUSA00411` v1.57, GoldHEN PRX)


Forked from : https://github.com/adri22235/MenyooSP-PS4 - Credits given below

**Improvements and PRs welcomed, especially self protections, and player trolling, ect, claude wouldnt do that **
----------------------------


MenyooMP is a modified version of the PS4 port of [MAFINS/MenyooSP](https://github.com/MAFINS/MenyooSP) that adds a **Network** menu, adapted from [OptiMenu](https://github.com/OptiTronOffical/OptiMenu).

> **Status:** The Network menu compiles but has **not been tested in a live session**.
>
> **No multiplayer connectivity is included.** MenyooMP does not create lobbies, add LAN play or connect to GTA Online. The network options only work when the game already has an active session.
>
> **Use responsibly:** Use it only in Story Mode or in private sessions where everyone has agreed. Do not use it on official online services.

---

## Changes in 1.0
- Added the Network menu
- Fixed the menu closing by itself the first time it was opened
- Fixed Back being able to leave the menu blank or stuck
- D-pad and Circle are blocked from game actions while the menu is open on a controller

---

## Network Menu

Without an active session, the menu shows `No active session`.

- **Session:** session info (player count and host status), teleport to nearest player, player blips
- **Per player:** teleport to, spectate, set waypoint, join vehicle, hide on your screen, show details
- **Local protections:** anti attach, clear effect spam, clear nearby objects, voice chat off

---

## Target
- **Game:** Grand Theft Auto V (`CUSA00411` EUR, Patch `1.57`)
- **Loader:** GoldHEN Plugin Loader
- **Plugin file:** `menyoomp_ps4.prx` (replaces `menyoomp_ps4.prx`; do not load both)

---

## Installation (FTP)

1. Download **`menyoomp_ps4.prx`** from the MenyooMP Releases page. If you do not already have Menyoo's asset folder, download **`menyooStuff.zip`** from the [original port's releases](https://github.com/adri22235/MenyooSP-PS4/releases).
2. Copy `menyoomp_ps4.prx` to your PS4 at:
   ```text
   /data/GoldHEN/plugins/menyoomp_ps4.prx
   ```
3. Copy the extracted **`menyooStuff/`** directory (vehicle/ped XMLs, language files, `PedList.txt`, etc.) to:
   ```text
   /data/menyooStuff/
   ```
4. Enable GoldHEN's Plugin Loader in `/data/GoldHEN/config.ini`:
   ```ini
   [PluginLoader]
   PluginLoader_Enabled = 1
   ```
5. Register the plugin under `[CUSA00411]` in `/data/GoldHEN/plugins.ini` (UTF-8 **without BOM**):
   ```ini
   [CUSA00411]
   /data/GoldHEN/plugins/menyoomp_ps4.prx
   ```
6. Boot GTA V `1.57`. Once Story Mode finishes loading, you will see the notification:
   `MenyooMP 1.0 (1.57) loaded! Open: R1 + Left (D-Pad)`.

---

## Default Controls (DualShock 4)
- **Open / Close Menu:** `R1` + `D-Pad Left`
- **Navigate:** `D-Pad Up` / `Down` / `Left` / `Right`
- **Select:** `Cross (X)`
- **Back:** `Circle (O)`

*(Button bindings can be customized in `/data/menyooStuff/menyooConfig.ini`.)*

---

## Port Architecture & Technical Notes

Bringing the full C++17 `MenyooSP` codebase to Orbis / FreeBSD 12 (`x86_64`) required solving several low-level PS4 / GTA V `1.57` incompatibilities:

- **FSELF Signing & GoldHEN Loader ABI:** Direct `create-fself ... --lib=menyoomp_ps4.prx` output (`0x1d3d154f` magic) so GoldHEN's plugin loader maps and decrypts the PRX properly, paired with raw `scePthreadCreate(&tid, NULL, ...)` instead of mismatched `pthread_attr_t` structures.
- **Explicit `.init_array` Execution (`link_prx.x` + `ps4_libcxx_shim.cpp`):** Relocates `.init_array`/`.fini_array` symbols inside `.data` (`DT_INIT_ARRAY = 0`) and invokes all static C++ constructors via `ps4_run_init_array()` on a dedicated 1 MB `sceKernelMmap` stack once the boot thread is alive.
- **ScriptHookV Fiber Emulation (`source/ps4_scripthookv.cpp`):** Hooks `IS_DLC_PRESENT`, switches into 1 MB cooperative script fibers (`scriptRegister`, `scriptWait`/`WAIT`), resolves 64-bit native hashes against PS4 `1.57` `eboot` offsets (`source/ps4_native_map.cpp`), and normalizes `const char*` native string returns (`flags & 1`).
- **Posix `FILE*` Migration & Lazy Loading:** Replaced `std::ifstream` hot loops and massive upfront text parsing (`PopulateAllPedAnimsList` with ~200k lines, `PopulateVoiceData`, `PopulateObjectModelsArray`, `PopulateCutsceneLabels`, `Language`) with buffered C `FILE*` I/O and on-demand submenu loading.
- **`CVehiclePool` Pointer Table Dereferencing (`source/ps4_overrides/Memory/GTAmemory.cpp`):** On PS4 `1.57`, `CVehiclePool` stores an array of 8-byte `CVehicle*` pointers (`stride = 8`) rather than inline structs; both `GTAmemory::GetVehicleHandles` and `worldGetAllVehicles` dereference each slot safely with null/canonical address guards.
- **MP/DLC Vehicle Anti-Despawn Bypass (`1.57`):** `GeneralGlobalHax::EnableBlockedMpVehiclesInSp` patches `shop_controller` (`0x39da738b`) and `carmod_shop` (`0x1dc6b680`) `.ysc` bytecode directly in the `scrProgram` table (`sceKernelVirtualQuery` + `sceKernelMprotect`), keeping Online/DLC vehicles (such as the Vigilante) persistent in Single Player and unlockable in Los Santos Customs.

---

## Building from Source

### Prerequisites
- [OpenOrbis PS4 Toolchain](https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain) with `OO_PS4_TOOLCHAIN` exported (LLVM/Clang `x86_64-pc-freebsd12-elf` + `create-fself`)
- [GoldHEN Plugins SDK](https://github.com/GoldHEN/GoldHEN_Plugins_SDK) (`GOLDHEN_SDK=/path/to/GoldHEN_Plugins_SDK`)

### Compile
```bash
export OO_PS4_TOOLCHAIN=/path/to/OpenOrbis/PS4Toolchain
export GOLDHEN_SDK=/path/to/GoldHEN_Plugins_SDK
make -j$(nproc)
```

Output binary: `bin/menyoomp_ps4.prx`.

To build with verbose boot diagnostics (`/data/menyoosp_boot.log` and stage notifications `[1/4]..[4/4]`):
```bash
make DEBUG_LOG=1 -j$(nproc)
```

---

## Credits & License
- **Upstream Author:** [MAFINS](https://github.com/MAFINS/MenyooSP) — Menyoo PC / `MenyooSP` (GNU GPL v3)
- **PS4 Port & Engineering:** **Adrián García Casado ([`@adri22235`](https://github.com/adri22235) · [García Casado Security Research](https://adri22235.github.io/))**
- **Network code:** adapted from [OptiMenu](https://github.com/OptiTronOffical/OptiMenu) by OptiTronOffical
- **Toolchain & SDK:** GoldHEN Team (`GoldHEN_Plugins_SDK`) and OpenOrbis Team

Licensed under the **[GNU General Public License v3.0](LICENSE)**.
