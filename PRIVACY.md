# Privacy Policy — Asteria Launcher

**Effective Date:** December 2026  
**Project:** Asteria Launcher (`https://github.com/brapopet22/asteria-launcher`)

Asteria Launcher is a free, non-commercial desktop launcher for **Minecraft: Java Edition**. Your privacy and account security are foundational to the application's design: **Asteria Launcher does not operate any backend server that collects, stores, proxies, or receives user data or credentials.**

---

## 1. Data Accessed During Sign-In

When you choose to sign in with a Microsoft account, Asteria Launcher communicates **directly from your computer** with official Microsoft, Xbox Live, and Minecraft Services APIs using OAuth 2.0 (`XboxLive.signin` and `offline_access` scopes).

The launcher retrieves only:
- Your Minecraft: Java Edition **UUID** and **player username** (to launch the game and display your active profile in the launcher UI).
- Short-lived Microsoft, Xbox Live, and Minecraft access tokens, along with a Microsoft refresh token so you do not have to re-authenticate on every launch.

Asteria Launcher **never sees, handles, or stores your Microsoft password**. Authentication takes place directly on Microsoft's official login page in your web browser.

## 2. How Tokens and Settings Are Stored

- **100% Local Storage:** All configuration files, game instances, and encrypted session data remain strictly on your local computer under `%APPDATA%\Asteria\`.
- **Windows DPAPI Encryption:** Microsoft and Minecraft session tokens are encrypted locally via **Windows Data Protection API (`CryptProtectData`)**, tied to your local Windows user profile.
- **No Cloud Sync or Third-Party Transmission:** Tokens and local preferences are never uploaded to the developer or any third party.

## 3. Telemetry and Analytics

Asteria Launcher collects **zero telemetry, zero analytics, zero crash-reporting uploads, and zero advertising identifiers**. Diagnostic logs are written solely to your local `%APPDATA%\Asteria\logs\` folder so you can inspect errors locally if needed.

## 4. Third-Party Services Contacted Directly by the Client

To sign you in and download official game files, the desktop application makes direct HTTPS requests from your device to official upstream services, subject to their respective privacy policies:

- **Microsoft / Xbox Live / Mojang:** `login.microsoftonline.com`, `user.auth.xboxlive.com`, `xsts.auth.xboxlive.com`, `api.minecraftservices.com`, `piston-meta.mojang.com`, `launchermeta.mojang.com`, `libraries.minecraft.net`, `resources.download.minecraft.net`
- **Mod Loaders & Modpacks:** `meta.fabricmc.net`, `maven.fabricmc.net`, `maven.neoforged.net`, `maven.minecraftforge.net`, `api.modrinth.com`, `cdn.modrinth.com`
- **Java Runtimes:** `api.adoptium.net`

## 5. Removing Your Data & Revoking Access

You have full control over your session data at any time:
1. **Remove an account in Asteria Launcher:** Deleting an account from the launcher immediately removes its locally stored DPAPI-encrypted token file from your computer.
2. **Revoke Microsoft OAuth Consent:** You can revoke Asteria Launcher's access to your Microsoft account at any time from Microsoft's official permissions page:  
   [https://account.live.com/consent/Manage](https://account.live.com/consent/Manage)
3. **Uninstall:** Deleting the `%APPDATA%\Asteria\` directory removes all local configuration, caches, and encrypted tokens.

## 6. Contact

If you have any questions about this Privacy Policy, please open an issue at:  
[https://github.com/brapopet22/asteria-launcher/issues](https://github.com/brapopet22/asteria-launcher/issues)

---

*NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.*
