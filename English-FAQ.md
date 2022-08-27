# About modpack itself

Use the modpack:
1. [Download the latest version from Releases `with suffix en_us`;](https://github.com/JieningYu/Cabricality/releases)
2. [Install the pack like this.](https://docs.modrinth.com/docs/modpacks/playing_modpacks/)

Can't launch the modpack: 
- Update KubeJS and Rhino to the latest versions. (Rhino from Modrinth is outdated so update from Curseforge) Or, use build.461 of KubeJS and build.182 of Rhino.
- `macOS` Clean all .DS_Store files under your .minecraft path. (shouldn't caused by this if you didn't touch the KubeJS assets files)

Some items from KubeJS have missing textures:
- KubeJS issue, can't be fixed at our side. Restarting Minecraft may work.

# About gameplay

Can't get Fluix quartz:
- Fluix blocks and other AE2 materials can be naturally generated in meteorites.

Can't make Extractor Machines work:
- It's not same as the extractor in Thermal, the extractors in this modpack require to next to the logs and right-clicking it for a while to extract resin under the machine (the machine's bottom shouldn't be blocked). This can be automated using deployers and resin can be collected using fluid pipes.

Can't use Laser Emitter: It's different from the original CAB's chaotic laser. In this modpack, you need to put Powered water above Fluid Hopper and put Laser Emitter under the Fluid Hopper. Left Click the Fluid Hopper (can be automated) will make a chain of explosion in front of the emitter. In this way, you can replace the cage lamp + hopper minecart way that in the original C:A&B Modpack. Examples:
- The explosions from the emitter can convert the Basalt blocks which is in front of it to Basalz Rods. After the explosions, the items can be collected and they will not vanish because of the explosions.
- The chaotic explosions can be used to make alchemy conversions just like the original C:A&B Modpack. The conversion results will appear above the fluid hopper (failed substrates won't be exported for now).