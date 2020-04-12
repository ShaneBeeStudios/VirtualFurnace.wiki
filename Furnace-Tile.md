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

We can do the same thing, but create a furnace first, so we can modify it a bit.   
**NOTE**: When create a furnace instance **DO NOT** use the FurnaceManager#createFurnace() methods. These methods will create a virtual furnace that starts ticking, when adding it to this tile, it will double tick it. We do not want that, so we will create a new instance of a furnace using the Furnace's constructor.
```java
// Create a new furnace
Furnace furnace = new Furnace("Mr Furnie", FurnaceProperties.FURNACE);
// Let's modify it a bit
furnace.setFuel(new ItemStack(Material.COAL, 64));
// Now we create our new tile
tileManager.createFurnaceTile(block, furnace);
```

## Tile Methods
Currently the tiles do not have much you can do with them, but let's go over what you CAN do.

### Open Inventory
After creating a tile, we can open the inventory to a player.   
Here is a little example method of how we do this.
```java
public void makeFurnace(Player player) {
    // Let's get the block the player is looking at
    Block block = player.getTargetBlockExact(20);
    // Now we shall create a new furnace object to use in our tile. 
    // We named it after the player, for fun!
    Furnace furnace = new Furnace(player.getName() + "'s Furnace");
    // Create a new furnace tile
    FurnaceTile furnaceTile = tileManager.createFurnaceTile(block, furnace);
    // After all this we can 'activate' the tile for the player
    // This just opens the inventory to the player
    furnaceTile.activate(player);
}
```

### Break Tile
This method is mainly used internally to drop the inventory when the player breaks the block attacked to this tile.   
When using this method, the tile will be removed from the virtual furnace ecosystem.   
In your own plugin, you can use this however you feel fit. 
```java
furnaceTile.breakTile();
```

## Tile Manager
The tile manager comes with a whack-a-doodle of methods to create tiles, get tiles, remove tiles, etc.   
Here is an example of getting a tile based on the block the player is looking at.   
**NOTE**: You'll probably want to do a null check before attempting to active, but Im not showing that kind of stuff in this example.
```java
public void test(Player player) {
    Block block = player.getTargetBlockExact(10);
    FurnaceTile tile = ((FurnaceTile) tileManager.getTile(block));
    tile.activate(player);
}
```

### Virtual Chunks
Read more about virtual chunks in the [**VIRTUAL CHUNK**](https://github.com/ShaneBeeStudios/VirtualFurnace/wiki/Virtual-Chunk) wiki.   
There is plenty more you can do. Check out the [**JAVA DOCS**](https://shanebeestudios.com/docs/plugins/VirtualFurnace/com/shanebeestudios/vf/api/TileManager.html) for more info!