# NEXUS Server Manager

> **"A powerful local Minecraft server management platform, built for creators, communities, and server owners."**

**Developed by Namith RN** — Founder & Developer  
Portfolio: https://namithrn.vercel.app  
GitHub: https://github.com/NamithRN

---

## Overview

> **Repository status:** This repository currently contains only this README; application source code and a downloadable installer are not included. The development and installation instructions below describe the intended application and cannot be followed from this repository as it stands.

**NEXUS Server Manager** is a native Windows desktop application built with Electron, React, TypeScript, Node.js, and SQLite for creating, configuring, launching, monitoring, and managing multiple local Minecraft Java Edition servers directly on your PC.

### Key Features

- **Real-Time Control Dashboard**: Live host CPU, RAM, Disk, and Network I/O telemetry alongside fleet status (`Total`, `Online`, `Offline`, `Players Online`) and recently accessed servers.
- **Server Creation Wizard**: Official upstream downloads & installers for **Vanilla**, **Paper**, **Purpur**, **Spigot** (via BuildTools), **Fabric**, **Forge**, and **NeoForge**, with automatic Java version detection & compatibility validation.
- **Multi-Server Management**: Run multiple servers concurrently on distinct ports and RAM limits with port conflict warnings and system RAM safety guards.
- **Live Server Console**: Real-time stdout/stderr stream with timestamps, error/warning highlighting, search, auto-scroll, command history, and direct stdin command execution.
- **Player Management**: Live player list with UUIDs, Kick, Ban/Pardon, OP/De-OP, Whitelist toggle & list management, and Max Players configuration.
- **Dedicated Plugin & Mod Managers**:
  - **Plugins** (Paper, Purpur, Spigot): Inspect `plugin.yml`/`paper-plugin.yml`, enable/disable, install local `.jar`, or browse compatible Modrinth plugins.
  - **Mods** (Fabric, Forge, NeoForge): Inspect `fabric.mod.json`/`mods.toml`/`neoforge.mods.toml`, enforce strict loader & Minecraft version compatibility, enable/disable, install local `.jar`, or browse compatible Modrinth mods.
- **World Management**: Scan worlds & dimensions, measure disk sizes, switch active world, create new worlds, export `.zip` archives, edit world settings, and delete worlds with typed confirmation.
- **Safe Backup System**: Automatically sends `save-off` → `save-all flush` → stages copy → `save-on` for running servers, supports scheduled auto-backups, retention pruning, pre-restore safety snapshots, and `.zip` export.
- **Server Properties Editor**: Both visual controls and raw `server.properties` editing.
- **Sandboxed File Manager**: Browse server files, create files/folders, rename, delete (with core file protection), edit text configs, import, and export.
- **Performance & Network**: Java process CPU/RAM, TPS & MSPT queries, RAM allocation presets (`Low-End`, `Balanced`, `High Performance`, `Custom`), Localhost/LAN/Public IP info, TCP port availability checks, Windows Firewall rule inspection, and live Minecraft Server List Ping (SLP) connection testing.
- **Security**: Electron `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, strict `contextBridge` IPC allowlist, path traversal protection, and official EULA enforcement.

---

## Prerequisites

- **Windows 10 / 11 (x64)**
- **Node.js 20+** and **npm 10+** (for building from source)
- **Java Runtime (JDK/JRE)**:
  - Minecraft `1.20.5+` requires **Java 21+**
  - Minecraft `1.18 – 1.20.4` requires **Java 17+**
  - Minecraft `1.17` requires **Java 16+**
  - Minecraft `1.12 – 1.16.5` works best with **Java 8 – 16**
- **Git** (only required if building **Spigot** servers via SpigotMC BuildTools)

---

## Installation (End Users)

1. Download the latest `NEXUS-Server-Manager-Setup-1.0.0.exe` installer from the Releases or `release/` folder.
2. Run the Windows installer and follow the setup wizard.
3. Launch **NEXUS Server Manager** from your Desktop or Start Menu.

---

## Development Instructions

```bash
# 1. Install dependencies
npm install

# 2. Rebuild native SQLite module for Electron (if needed)
npm run rebuild

# 3. Start Vite + Electron in development mode
npm run dev
```

### Type-Checking & Manual Build

```bash
# Type-check renderer TypeScript
npx tsc --noEmit

# Compile Electron main & preload TypeScript
npm run build:main

# Build renderer bundle with Vite
npm run build:renderer

# Full build
npm run build
```

---

## Windows EXE Build Instructions

To generate a distributable Windows NSIS `.exe` installer:

```bash
npm run dist
```

The packaged installer will be output to:

```text
release/NEXUS-Server-Manager-Setup-1.0.0.exe
```

---

## License

Open-source under the **MIT License**. See [LICENSE](./LICENSE).
