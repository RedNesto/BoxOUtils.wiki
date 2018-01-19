# Sponge - Custom Drops

The Custom Drops lets you decide which block/mob drops what. There is two configuration files for this feature: 
 one for the blocks, the other one for the mobs, respectively called `blocksdrops.conf` and `mobsdrops.conf`.

By default, the Custom Drops is disabled (like all this plugin's features). To enable it, go into the plugin's
 configuration directory and open the blocksdrops.conf or mobsdrops.conf file, then set `enabled` on `true`; that's it!
 
Now you have enabled this feature, you can start configuring it.
 
During the rest of the article, we will talk about the blocks, but everything also applies to Mobs, but instead of `blocks`, you use `mobs`.

# Defining Custom Drops

Now, make a new category called `blocks`, inside it you can put any category you want which have for name the item ID of the target block, like `"minecraft:iron_ore"`.

The file looks like this now:

```
enabled=true
blocks {
  "minecraft:iron_ore" {
  }
}
```

Then, we can define a custom drop inside the `drops` array. Since this is an array, we can put as many objects as we want:

```
enabled=true
blocks {
  "minecraft:iron_ore" {
    drops=[
    ]
  }
}
```

Now we put an object with the properties `type` (the Minecraft item ID of the additional drop) in the array.
You can also use my API [FileInventories](https://github.com/RedNesto/FileInventories) for more control over items with the property `file_inv_id`.
We can also put a `chance`, which will define the chance of dropping this item, but this is optional.

```
enabled=true
blocks {
  "minecraft:iron_ore" {
    drops=[
      {
        type="minecraft:cobblestone"
        chance=25
      }
    ]
  }
}
```

This is the end if you only want to drop a cobblestone 25% of the time we break an iron ore. But we can go further; we can also give experience for breaking the ore:

```
enabled=true
blocks {
  "minecraft:iron_ore" {
    experience=5
    drops=[
      {
        type="minecraft:cobblestone"
        chance=25
      }
    ]
  }
}
```

But you can also totally remove the drops from a block by using `overwrite`:

```
enabled=true
blocks {
  "minecraft:iron_ore" {
    experience=5
    overwrite=true
    drops=[
      {
        type="minecraft:cobblestone"
        chance=25
      }
      {
        type="minecraft:ingot"
      }
    ]
  }
}
```

The same goes for experience with `exp-overwrite`.

You can also define the quantity of one loot to drop with `quantity` by using the syntax `min-max`:

```
enabled=true
blocks {
  "minecraft:iron_ore" {
    experience=5
    overwrite=true
    drops=[
      {
        type="minecraft:cobblestone"
        chance=25
      }
      {
        type="minecraft:ingot"
        quantity=2-4
      }
    ]
  }
}
```
