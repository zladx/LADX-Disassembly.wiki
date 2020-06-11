## Overview

This page describes the **high-level workings of Link's Awakening game engine**. It explains how the engine is structured, how the various subsystems are made, and how the programming decisions impact the game design itself.

(N.B.: for low-level details or hacking notes, use more detailed documentations, like the [[Maps data format documentation|Maps data format]].)

## The main render loop

_TODO_

_See https://kemenaran.winosx.com/posts/links-awakening-render-loop/_

## Room transitions

_TODO_

## Objects tilesheets

_TODO: explain how tilesheets are loaded, how `FF` means "keep" current, and how it does affect the map layout_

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