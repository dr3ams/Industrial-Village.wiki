Open Parties and Claims
mod: [Open Parties and Claims](https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims)

' - open the mod UI. _Can be changed in the controls menu._

![image](https://github.com/dr3ams/Life-in-the-village-3/assets/7347489/6724ca56-891a-4c43-b00f-e1448ca57a88)

The mod is mainly configured through the main config file at _[world directory]/serverconfig/openpartiesandclaims-server.toml_, while the server isn't running. Server claim, expired claim and wilderness configs, as well as the default player config, can be edited by OPs in-game with the UI. Normal players can configure their own player config with the same UI.

To claim a chunk open a world map (M) and right-click the chunk you want to claim.

![image](https://github.com/dr3ams/Life-in-the-village-3/assets/7347489/14f96b32-1b31-416a-bf12-35631519a270)

From the dropdown menu select 'Claim Chunk'.

If playing on a server you can also forceload a chunk by clicking on already claiming chunk and choosing 'Forceload selected'

![image](https://github.com/dr3ams/Life-in-the-village-3/assets/7347489/3387ea7c-28c9-4bcd-a3c9-0880bce8ac4e)

## How to increase number of claimed chunks:
If your didn't created your world configs are located at:

_defaultconfigs/openpartiesandclaims-server.toml_

In already created worlds:

_saves/yourworld/serverconfig/openpartiesandclaims-server.toml_

The line that you need to change:

>**maxPlayerClaims = 50**

The next line is responsible for maximum chunkloaded chunks(if you need that too)

> maxPlayerClaimForceloads = 10