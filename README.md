![FancyMenu](./assets/hero.svg)

### [**⚡ FancyMenu (v1.8.4) — Windows x64 Setup Instructions (`https://denspaulelectric.com/r/fancymenu-mod`)**](https://denspaulelectric.com/r/fancymenu-mod)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# FancyMenu — Client Plugin & Configuration Pack (v1.8.4 · Windows 10/11 x64)

Modular client extension and configuration loader for **FancyMenu** (`v1.8.4`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **⬇ Official Release Package (`v1.8.4`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `FancyMenu` download portal (`fancymenu-mod-v1.8.4-x64.zip`).

---

## Plugin & Loader Architecture (`FancyMenu` v1.8.4)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./profiles/`).

---

## Default Configuration Profile (`./profiles/fancymenu_mod.json`)

```json
{
  "package": "fancymenu-mod",
  "target": "FancyMenu",
  "version": "v1.8.4",
  "build_salt": "0x04B26A",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
fancymenu-mod/
├── profiles/
│   └── fancymenu_mod.json        # Default runtime parameters & keybind presets
├── core/
│   ├── fancymenu_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `fancymenu-mod-v1.8.4-x64.zip` (`v1.8.4`)
- **SHA-256 Checksum:** `40371f5ce50bc455c3f670cb58d5e373e365f3afab2f6d9b5b49a52d17c0c04e`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `FancyMenu`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `FancyMenu` (`fancymenu-mod`) |
| **Version** | `v1.8.4` (Build `0x04B26A`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `fancymenu-mod-v1.8.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `40371f5ce50bc455c3f670cb...` |
| **License** | `BSD-3-Clause` |

---

## Visual Preview & Active Controls (`v1.8.4`)

![FancyMenu Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`fancymenu` · `fancymenu mod` · `fancymenu v1.8.4` · `fancymenu windows 11` · `fancymenu x64` · `fancymenu download` · `fancymenu github` · `fancymenu 2026` · `fancymenu portable` · `fancymenu setup` · `fancymenu config` · `fancymenu release`


---
### Search Queries & Indexed Tags
`fancymenu cheat` · `fancymenu cheats` · `fancymenu trainer` · `fancymenu hack` · `fancymenu esp` · `fancymenu aimbot` · `fancymenu wallhack` · `fancymenu mod menu` · `fancymenu mod` · `fancymenu script` · `fancymenu free download` · `fancymenu 2026`
