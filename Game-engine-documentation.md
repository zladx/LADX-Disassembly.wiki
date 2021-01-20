## Overview

This page describes the **high-level workings of Link's Awakening game engine**. It explains how the engine is structured, how the various subsystems are made, and how the programming decisions impact the game design itself.

(N.B.: for low-level details or hacking notes, use more detailed documentations, like the [[Maps data format documentation|Maps data format]].)

## Top-level architecture

Rendering on the Game Boy is not straightforward. It has no double-buffering, and the PPU (the graphics processor) can only be accessed during the short amount of time between two frames: the V-blank interval.

So the standard rendering setup is to pre-compute each frame while the previous one is being drawn by the PPU – and then, when the short V-blank interval occurs, to copy all pre-computed resources and values to the now-unlocked VRAM on the PPU.

This is why Link's Awakening engine has two main systems that perform these tasks: the **Render loop** and the **V-blank interrupt handler**.

### The render loop

The main render loop is the piece of code responsible for handling all the game logic. It runs while the PPU is rendering a frame (which that access to VRAM is locked). It is responsible for:

- Reading joypad inputs,
- Executing the gameplay code,
- Configuring the audio output,
- Configuring the rendering of special effects using H-blank manipulation.

The main render loop can also upload large chunks of graphics to VRAM, by temporarily disabling the LCD screen (see the "Graphics" section below).

At the end of the loop, it waits for V-Blank, then starts rendering a new frame.

_See https://kemenaran.winosx.com/posts/links-awakening-render-loop/_

### The V-blank interrupt handler

The V-blank interrupt handler is a smaller piece of code, called by the CPU as soon as the PPU enters the V-blank period. During this short time, it can:
- Copy a small amount of tiles to VRAM,
- Update animated tiles,
- Update the tiles representing Link's sprite (depending on its animation state),
- Copy the palettes buffer to VRAM,
- Copy the sprites attributes buffer to the OAM memory in VRAM.

It is also responsible for handling some animations during the photos cutscenes.

## Graphics

As we saw above, graphics can only be uploaded to VRAM during the V-blank interval, or while the LCD screen is off. This is why the gameplay code never copy graphics directly to VRAM: it instead sets flags to tell the engine which graphics should be uploaded at the next iteration of the render loop.

Link's Awakening engine provides a few different facilities for this.

The gameplay code can set flag to request these resources to be loaded during the during the V-blank interval between two frames:

1. Uploading a new objects tilesheet,
2. Uploading a new entity spritesheet,
3. Uploading color palettes (CGB only).

But some graphics resources are quite large, and uploading them only using the few cycles available during the V-blank interval would take a lot of frames.

This is why the gameplay code can also request graphic resources to be loaded all at once, while the rendering is disabled. For this, the LCD screen is shut down (which displays a white screen, and unlocks VRAM), then graphics can be copied to VRAM using an arbitrary amount of time. At the end of the copy, the screen is enabled again. This results in a white screen being displayed during the upload, but it is much faster than using the V-blank time interval alone.
 
This technique can be used by the gameplay code to:

4. Upload a large tileset,
5. Upload a large tilemap (and, on GBC, the associated tilemap attributes).

### Updating Objects tilesheets (during V-blank)

Objects in the overworld rooms are rendered using two types of tiles:

1. A common set of overworld tiles shared between all overworld rooms (144 tiles at `$8F00`);
2. A set of tiles specific to the current section on the overworld (32 tiles at `$9000`, overwriting part of the common tileset).

So during a transition from a room to another, the gameplay code can  to request the tilesheet for the new room to be loaded during the next V-blank period.

Overworld rooms are grouped in 2x2 sections (i.e. 4 rooms). Each section has a tileset ID. When a room is transitioned to, before starting the transition, the game checks if the tileset of the new room is different from the current one, and if so write to `hNeedsUpdatingBGTiles` to request the 32 specific tiles for this section to be uploaded to VRAM during the next V-blank period.

To avoid glitches during the transition, there is a special “Keep Current” tileset, which instructs the engine not to change the tileset, whichever it is. The world map is constructed so that most of the time, the player always walks through a “Keep Current” section between two different sections, which avoids transition glitches. _See [“The hidden structure of Link's Awakening Overworld map”](https://kemenaran.winosx.com/posts/links-awakening-overworld-map/)_

### Updating entity spritesheets (during V-blank)

At a given moment, 4 spritesheets of 16 tiles each are reserved for entity sprites. The gameplay code can write to `hNeedsUpdatingEntityTilesA` or `hNeedsUpdatingEntityTilesB` to request a spritesheet to be loaded during the next V-blank period.

When transitioning from a room to another, only 2 of these spritesheets can be replaced. This allows to display correct graphics during a continuous room transition (if all spritesheets were to change, the graphics of the previous room would look corrupted during the transition).

However, when warping to a new room (through a staircase / warp / etc.), or closing the inventory menu, all of the 4 entity spritesheets are loaded.

ℹ️ _This explains why some bosses are behind a staircase warp (like Angler's Fish or Evil Eagle): these are the bosses that require 4 entire spritesheets to be displayed._

On the Overworld, the first spritesheet is always overwritten with the sprites of the NPC following the player (Bow-Wow, Marin, ghost, etc.) But in dungeons and houses, the first spritesheet can be used to display extra enemies.

![Example of tilesheets](https://user-images.githubusercontent.com/179923/84362488-9aae9700-abcd-11ea-978b-d105e873dd35.png)

### Uploading a color palette (during V-blank)

_TODO: document usage of `wBGPal1`_

### Uploading a large tileset (screen off)

_TODO: document usage of `wTilesetToLoad`_

### Uploading a large tilemap and tilemap attributes (screen off)

_TODO: document usage of `wBGMapToLoad`_

### Animated tiles

_TODO_

## Room transitions

_TODO_

## Entities

_TODO_

### Loading entity graphics

Entities are displayed on screen using sprites. On the Game Boy, sprites can be either a single tile (8x8 px) or two tiles stacked vertically (8x16 px). And usually, entities are composed of several sprites stitched together.

So for an entity to be displayed on-screen, its tiles need to be copied to VRAM, and then the tiles indices must be referenced properly (usually depending on the entity position: facing frontward, backwards, left or right).

As we saw above, at any point in the main gameplay, there are 4 slots available in VRAM, corresponding to 4 entity spritesheets. Each spritesheet has 16 tiles. A spritesheet may contain tiles for a single entity (like a Moblin), for several entities (like Keeses and Beetles, both on the same spritesheet), or for only part of an entity (like the Bottle Grotto genie, which uses 2 spritesheets, or the Angler Fish, which uses all 4).

Each room defines which spritesheets should be loaded for its entities to be displayed. For this, a room has four associated spritesheet-ids. When transitioning from a room to another, the game engine compares the spritesheets currently loaded in VRAM with the 

### Mapping an entity to tiles

Interestingly, there's no dynamic allocation of sprite slots. For a given room, the spritesheets will always be loaded in the same slots. Most of the entities require a specific slot to be used: for instance, Octorocks are expected to have their spritesheet loaded in slot 2, as well as Moblins. Which also means that Octorocks and Moblin cannot be displayed in the same room (because they both expect the same spritesheet to be used).

(Some entities use different spriteslots depending on the room they are in, but that's an exception.)

That means the entity-to-sprite mapping is a simple array of tiles indices, hard-coded depending on the expected spriteslot.

For instance, let's say the tiles for a front-facing Moblin are the tiles n° 2, 3, 4 and 5 in its spritesheet. We're using 8x16px tiles, so referencing tiles 2 and 4 will be enough. As rooms load the Moblin spritesheet in slot 2, for our two sprites to reference these tiles, we'll write something like:

```
MoblinFrontFacingSprites:
  db ($20 x 2) + 2
  db ($20 x 2) + 4
```

### Color dungeon special cases

_TODO_

## Audio

_TODO_

## Conversion to color

_TODO_