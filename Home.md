Welcome to the RRP wiki!

RRP stands for Runtime Resource Pack

## How RRP works
RRP uses a mixin to register a custom implementation of ResourcePack which acts as an artificial file system.
the resource pack stores these assets and when Minecraft asks for them, we give it to them, this way RRPs are always
compatible with resource packs and other mods can override your textures.
RRP is registered as the 2nd to last resource pack in the list, just above vanilla, which means you can override
vanilla assets, but not modded ones.

## Getting started
https://github.com/Devan-Kerman/RRP/wiki/Adding-Resources