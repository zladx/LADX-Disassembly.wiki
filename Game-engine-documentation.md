## Overview

This page describes the **high-level workings of Link's Awakening game engine**. It explains how the engine is structured, how the various subsystems are made, and how the programming decisions impact the game design itself.

(N.B.: for low-level details or hacking notes, use more detailed documentations, like the [[Maps data format documentation|Maps data format]].)

## The main render loop

_TODO_

_See https://kemenaran.winosx.com/posts/links-awakening-render-loop/_

## Room transitions

_TODO_

## Objects tilesheets

Objects in the overworld rooms are rendered using two types of tiles:

1. A common set of overworld tiles shared between all overworld rooms (144 tiles at `$8F00`);
2. A set of tiles specific to the current section on the overworld (32 tiles at `$9000`, overwriting part of the common tiles set).

Overworld rooms are grouped in 2x2 sections (i.e. 4 rooms). Each section has a tileset ID. When a room is transitioned to, before starting the transition, the game checks if the tileset of the new room is different from the current one, and if so load the 32 specific tiles for this section into VRAM at `$9000`.

To avoid glitches during the transition, there is a special “Keep Current” tileset, which instructs the engine not to change the tileset, whichever it is. The world map is constructed so that most of the time, the player always walks through a “Keep Current” section between two different sections, which avoids transition glitches. _See [“The hidden structure of Link's Awakening Overworld map”](https://kemenaran.winosx.com/posts/links-awakening-overworld-map/)_

## NPC tilesheets

At a given moment, up to 4 tilesheets of `0x100` tiles each are reserved for NPC / sprites / OAM display.

When transitioning from a room to another, only 2 of these tilesheets can be replaced. This allows to display correct graphics during a continuous room transition (if all tilesheets were to change, the graphics of the previous room would look corrupted during the transition).

However, when warping to a new room (through a staircase / warp / etc.), or closing the inventory menu, all of the 4 NPC tilesheets are loaded.

ℹ️ _This explains why some bosses are behind a staircase warp (like Angler's Fish or Evil Eagle): these are the bosses that require 4 entire tilesheets to be displayed._

The tilesheets are indexed in a table at `20:7373`. Note that the first entry is overwritten with the sprites of the NPC following the player (Bow-Wow, Marin, ghost, etc.)

![Example of tilesheets](https://user-images.githubusercontent.com/179923/84362488-9aae9700-abcd-11ea-978b-d105e873dd35.png)

## Entities

_TODO_

## Audio

_TODO_

## Conversion to color

_TODO_