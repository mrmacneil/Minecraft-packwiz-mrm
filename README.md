# FAbric — Minecraft 26.3 modpack

Packwiz pack for Aaron's Fabric server. Minecraft 26.3, Fabric Loader 0.20.1, Java 25.

71 mods: 27 client-only, 38 both sides, 6 server-only. Everyone runs the identical
client set (parity) — the pack syncs additions, updates, and removals on every launch.

## Players: one-time setup (Prism Launcher)

1. Install Java 25 (Temurin): https://adoptium.net/temurin/releases/?version=25
2. In Prism Launcher: Add Instance → Custom → Minecraft 26.3 → Fabric Loader 0.20.1.
3. Download `packwiz-installer-bootstrap.jar`:
   https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest
4. Put that jar in the instance's `.minecraft` folder.
5. Edit instance → Settings → Custom commands → Pre-launch command:
   `"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/mrmacneil/Minecraft-packwiz-mrm/main/pack.toml`
6. Launch. First launch downloads all mods; later launches auto-sync changes.

## Server

Same pack, server side: run the bootstrap with `-s server` in the server folder,
or use the staged server kit. Server-only mods are flagged `side = "server"` and
never download to clients.
