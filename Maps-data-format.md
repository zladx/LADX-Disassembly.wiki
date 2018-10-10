This page documents the data format used by Zelda: Link’s Awakening maps.

_Note: this is pretty much a work-in-progress._

# Map room pointers

Maps store a partial address to rooms, in a two-bytes little-indian format. (However they don't store the bank to look the room for; this is hardcoded in the game).

Maps are located at:

- `0x24000` (`09:4000`): Overworld map (512 bytes)
- `0x28000` (`0A:4000`): Dungeons 1-6 map (512 bytes)
- `0x2BB77` (`0A:7B77`): Color Dungeon map (64 bytes)
- `0x2C000` (`0B:4000`): Dungeons 7-8 map (512 bytes)

Some rooms may be unused; and some pointers may not point to a valid room.

# Room data format

A room is made of:

- a two-bytes header,
- a list of objects.

## Room header

- 1st = Animation index: "set it to different values to control things like water animation and torch and lamp animations." This would make certain tiles animate.
- 2nd = (Nybble encoded) First 4 bits (0 in 0D) = Wall template (Defining floor and walls). For example, 	$93 = 9 = walls, 3 = floor type
Regular tiles = $00 - $EB
Door tiles = $EC - $FD
	$EC - EF = Key Door
	$F0 - $F3 = Closed door
	$F4 - $F7 = Open door

## Alternate layouts

Rooms can have an **"alternate" layout**. I'm not sure where or how these are swapped in, but they all come directly after the room they're an alternate of. For example, after the Egg, the unreferenced room is the Egg opened; for Eagle's Tower, the next one is the spun-around version, etc.

For instance `DungeonsAUnreferenced02` is the alternate Goriya room you see when you have the Magnifying Glass.

# Objects data format

An object type is defined by its first nybble:

* `E`: Advance 5 bytes (warp data)
* `C`: Advance 3 bytes (vertical object)
* `8`: Advance 3 bytes (horizontal object)
* `D`, `B`, `A`, `9`: ¯\\_(ツ)\_/¯ These don't seem to ever be used by the game.
* `F`, `0-7`: Advance 2 bytes (standard object)

See the [Neo parser](https://github.com/Xkeeper0/links-awakening-junk/blob/master/neo/lib/LinksAwakening/RoomData.php#L51) for how they work.

# Overlay data

_# TODO_

# Palette data

_# TODO_

# Chests data

_# TODO_

# Resources and References

- [Artemis251's Link's Awakening Cache](http://artemis251.fobby.net/zelda/index.php): ROM map, maps data format
- [Xkeeper's Link's Awakening depot](xkeeper.net/hacking/linksawakening/): maps tilesets and save format infos
- [Xkeeper's Link's Awakening map parser](https://github.com/Xkeeper0/links-awakening-junk/blob/master/neo/lib/LinksAwakening): source corde for the map parser
- [LALE](https://github.com/Fatories/LALE) : level editor, notes on maps data format