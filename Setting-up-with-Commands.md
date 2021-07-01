There are a couple of commands within RedSkyBlock which can be used to help set up the plugin.

To begin, you should run `/is createworld <worldname>` `/is setworld <worldname>` to determine the SkyBlock master world.

**The createworld command**: This command will create a new world and set it as the SkyBlock master world for the plugin. This command will also generate a nether world [only] if nether islands are enabled in the config.yml.

**The setworld command**: This command will set the world the sender is standing in as the SkyBlock master world for the plugin.

**The setzone command**: This command must be used to establish the boundaries of the custom island zone--the zone which holds the island template to copy when generating new islands--first use `/is setzone 1` at the first corner of the island zone then move to the second corner and use `/is setzone 2`.

**The customspawn command**: This command must be used to establish the initial spawning point on custom islands. After setting zone pos 1 and zone pos 2, just stand where the player should spawn on the island and type `/is customspawn`.

**The updatezone command**: This command will update any changes made within the designated island zone.

Run the `/is updatezone` command.

Now for nether islands:
Fortunately, the process for setting up nether islands is the same! The only differences are the commands which will be used to establish nether islands.

**The netherzone command**: This command `/is netherzone <1/2>` is the nether version of the `/is setzone <1/2>` command. Use it in the same way to determine a nether island zone.

**The updatezone command**: That's right! You use the same command to update the nether zone. However, it must be used like this: `/is updatezone nether`

That's it for setting up with commands! Now let's move on to detailed examples for using some of the more complex core commands found in RedSkyBlock like the [player commands](https://github.com/RedCraftGH/RedSkyBlock/wiki/Player-Commands) or if you can't wait jump right into [creating an island](https://github.com/RedCraftGH/RedSkyBlock/wiki/Creating-an-Island).