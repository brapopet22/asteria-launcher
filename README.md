<p align="center">
  <img src="assets/asteria-icon.png" alt="Asteria Launcher Logo" width="112" height="112" />
</p>

<h1 align="center">Asteria Launcher</h1>

<p align="center">
  A lightweight, non-commercial desktop launcher for <strong>Minecraft: Java Edition</strong> built for a private community of friends.
</p>

<p align="center">
  <a href="#overview">Overview</a> •
  <a href="#microsoft-authentication">Authentication</a> •
  <a href="#security--integrity">Security</a> •
  <a href="PRIVACY.md">Privacy Policy</a>
</p>

---

> **Disclaimer:** Asteria Launcher is an independent, fan-made desktop application.  
> **NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

## Overview

**Asteria Launcher** is a free, private-community Windows desktop launcher built with **Tauri v2**, **Rust**, and **React**. It is designed to simplify managing isolated **Minecraft: Java Edition** instances, official mod loaders, and Java runtimes for a small group of friends playing together on private multiplayer servers.

This repository serves as the official public information and privacy documentation hub for Asteria Launcher.

### Key Capabilities

- **Official Microsoft Account Sign-In:** Authenticates legitimate Minecraft: Java Edition accounts directly against Microsoft, Xbox Live, and Minecraft Services.
- **Isolated Game Instances:** Keeps worlds (`saves/`), screenshots, settings, and mods separated per instance without interfering with the official Minecraft Launcher.
- **Official Mod Loaders & Modpacks:** Supports Vanilla, Fabric, Forge, and NeoForge instances with automated synchronization from official Modrinth manifests.
- **Managed Java Runtimes:** Automatically provisions isolated Eclipse Temurin (Adoptium) Java 17, 21, and 25 runtimes per Minecraft version.
- **Hardware-Aware Defaults:** Detects local RAM and dedicated GPUs on Windows to configure stable memory and graphics settings out of the box.

## Microsoft Authentication

Asteria Launcher implements the standard Microsoft OAuth 2.0 authentication flow directly from the user's device:

1. **OAuth 2.0 Authorization Code + PKCE (`S256`)** via the system web browser with a local loopback callback (`http://localhost`), or **OAuth 2.0 Device Code Flow** as a fallback.
2. Requests only the minimal scopes required for Minecraft: Java Edition sign-in: `XboxLive.signin` and `offline_access`.
3. Exchanges tokens directly with official Microsoft / Xbox Live / Mojang endpoints:
   - `login.microsoftonline.com`
   - `user.auth.xboxlive.com`
   - `xsts.auth.xboxlive.com`
   - `api.minecraftservices.com`
4. Verifies Minecraft: Java Edition profile ownership (`/minecraft/profile`) before launching authenticated sessions.

No login credentials or OAuth tokens ever pass through any developer-operated server.

## Security & Integrity

- **Encrypted Local Token Storage:** On Windows, authentication tokens are encrypted locally using the operating system's **Windows DPAPI (`CryptProtectData`)**, bound to the current Windows user account.
- **Strict Official Download Allowlist:** Game binaries, assets, libraries, mod loaders, Java runtimes, and mods are downloaded strictly from official upstream hosts (`piston-meta.mojang.com`, `launchermeta.mojang.com`, `libraries.minecraft.net`, `resources.download.minecraft.net`, `meta.fabricmc.net`, `maven.fabricmc.net`, `maven.neoforged.net`, `maven.minecraftforge.net`, `api.modrinth.com`, `cdn.modrinth.com`, `api.adoptium.net`).
- **Cryptographic Verification:** Downloaded artifacts are validated against upstream cryptographic checksums (`SHA-512` / `SHA-256` / `SHA-1`) with path-traversal protection before writing to disk.
- **Zero Telemetry & Zero Monetization:** Asteria Launcher is 100% free, contains no ads, no tracking, and no commercial features.

## Privacy Policy

Please review our full [Privacy Policy](PRIVACY.md) for details on how authentication tokens and local settings are handled, as well as how to sign out or revoke Microsoft OAuth consent at any time.

## Support & Contact

For questions, privacy inquiries, or application verification requests, please open an issue in this repository:  
[https://github.com/brapopet22/asteria-launcher/issues](https://github.com/brapopet22/asteria-launcher/issues)
