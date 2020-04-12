Furnace tiles allow you to create virtual furnaces and attach them to blocks. They will work similarly to a regular vanilla Minecraft furnace.

## Basic Info
- Like a vanilla furnace, these furnaces will only tick when the chunk is loaded. If a player leaves the chunk area, the chunk unloads, the virtual furnace will not tick.
- The furnace will tick and function just like a real furnace. When the player right clicks the block the inventory will open to them.

## Create Furnace Tile
There are a few methods for creating furnace tiles, lets take a look at how we can do this.   
For starters, we are going to want to get an instance of the TileManager from the VirtualFurnaceAPI, after that, we can begin to make furnace tiles.   
Once this tile is created, as long as the chunk is loaded it will begin ticking and be usable.

### Based on coordinates
We can create a furnace tile based on a set of coordinates.    
This simple method will create a virtual furnace named "My Furnace", located in the main world at the location of the block at the coordinates 1, 1, 1.
```java
World world = Bukkit.getWorlds().get(0);
// Create a furnace tile based on a specific set of coordinates
FurnaceTile furnaceTile = tileManager.createFurnaceTile(1, 1, 1, world, "My Furnace", FurnaceProperties.FURNACE);
```

### Based on a block
We can create a furnace tile based on a block itself.
```java
// block = an instance of a block
FurnaceTile blockTile = tileManager.createFurnaceTile(block, "MyTile", FurnaceProperties.FURNACE);
```