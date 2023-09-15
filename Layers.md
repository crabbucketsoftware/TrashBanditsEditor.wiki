Each level and room is comprised of multiple layers. The list of layers can be found on the left side of the editor. You can toggle a layer's visibility on and off by clicking on the "eye" icon next to the layer's name. 

There are two types of layers: 

- ### Asset Layers
  Used for placing Assets. Assets include platforms, triggers, decorations and more. Many assets have variables that can be adjusted to modify their behavior in game.

  Most assets have a default layer that they will be place into, but can usually be placed manually into any layer.

- ### Tile Layers
   Used for placing Tiles. Tiles are meant to make up the bulk of the level’s terrain, such as the floors and walls. 

### Layer Depth
Layers are sorted by depth, with layers at the top of the list appearing in front of any layers below them.

### List of Layers
(* Tile Layers)
 - Ground (False) *
   - Used for creating ground that doesn't "exist," e.g. it has no collisions, and will disappear when the player touches it. Can be used for creating secret areas and hiding collectibles.
- Triggers
   - The default layer for triggers. Triggers are assets that typically cause events to happen in the game.
- DecorationTop
   - For placing decorations that are drawn on top of the player.
- Instances
   - The default layer for NPCs, enemies, and collectibles. Also the layer the player is spawned into.
- Platforms
   - The default layer for stationary and moving platforms.
- Ground *
   - Used for building the majority of the level's solid terrain, i.e. floors and walls.
- DecorationBottom
   - For placing decorations drawn beneath the player. Recommended for smaller assets such as trash and other clutter.
- DecorationBottom2
   - Identical to DecorationBottom, but drawn even lower. Recommended for larger background assets such as fences, power poles, etc. to keep them separate from smaller decorations.
- Midground *
   - For drawing "back walls," typically for underground areas.