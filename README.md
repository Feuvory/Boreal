<img src="docs/img/boreal.png" width="96" alt="Boreal">

# Boreal

A free, non-commercial Minecraft: Java Edition launcher for low-end PCs, written in Rust. [Русская версия](README.ru.md)

![Boreal](docs/img/screens.png)

- Microsoft sign-in in the system browser (OAuth 2.0 with PKCE). The launcher never sees the password
- Checks that the player owns Minecraft: Java Edition
- Downloads game files from official Mojang servers by default and verifies their hashes
- Separate instances with Fabric, Quilt, Forge, NeoForge or the plain game, a catalog with Modrinth and CurseForge
- Worlds, servers, resource packs, data packs and pictures managed from the launcher
- Imports and exports Modrinth, CurseForge, Prism and MultiMC packs
- Server browser: our picks plus two open monitoring APIs, with banners, sorting and filters
- Backgrounds, corner characters, Prism cat packs and your own pictures
- Discord status with the server or world and the game version
- Ely.by and other third-party sign-in servers for players who use them
- Tokens are stored in Windows Credential Manager or Secret Service, never in plain files
- No telemetry, no ads

The game cannot be played without a signed-in account. If the sign-in servers are unreachable, a previously verified account keeps working for up to 7 days.

## Download

Get the latest build from [Releases](https://github.com/Feuvory/Boreal/releases). Unpack it and run `boreal.exe` (Windows) or `boreal` (Linux).

## Status

In development. Microsoft sign-in will work once Mojang approves the launcher. Requires Windows 10/11 x64 or Linux x64.

## Создатели
- mlechny (Designer, creator)
- claude (Coder)
  
## License

Copyright (c) 2026-2027 Mlechny. All rights reserved, see [LICENSE](LICENSE). Third-party components are listed in [THIRD-PARTY](THIRD-PARTY/README.md).

[![Made with Slint](docs/img/made-with-slint.png)](https://slint.dev)

Not affiliated with or endorsed by Mojang or Microsoft.
