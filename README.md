# Stonebound

Stonebound is a Windows voxel survival sandbox built on the Luanti engine and VoxeLibre gameplay base, with original Stonebound menus, branding, music, sounds, launcher, settings, and content overrides.

## Install

Download `Stonebound-Setup-<version>-win64.exe` from [Releases](https://github.com/bellasaunders25/stonebound-official/releases). The installer includes the engine, game content, launcher, and required native libraries. Java and Gradle are not required.

The default install is per-user under `%LOCALAPPDATA%\Programs\Stonebound`. Setup creates Start Menu and desktop shortcuts and asks Windows to pin Stonebound to the taskbar. Recent Windows versions may require the player to confirm the taskbar pin manually.

## Updates

`StoneboundLauncher.exe` checks the repository's latest stable GitHub release on every launch. When a newer installer is available, the launcher:

1. Shows a Stonebound update screen.
2. Downloads the matching Windows installer and SHA-256 checksum.
3. Verifies the package before running it.
4. Installs the update silently and restarts Stonebound.

Network errors never block offline play. Worlds, skins, resource packs, controls, and settings are not included in update payloads and remain in the Stonebound install data directory.

## Licensing

The generated game distribution contains modified VoxeLibre content under GPL-3.0-or-later and Luanti components under LGPL-2.1-or-later. Exact upstream tags and commits, license copies, and modification locations are documented in [`replatform/third_party/NOTICE.md`](replatform/third_party/NOTICE.md).

Stonebound branding and user-supplied audio are original project assets and are not Minecraft or Mojang assets. Stonebound is not affiliated with Mojang or Microsoft.
