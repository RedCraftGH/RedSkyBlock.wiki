There are a couple of commands within RedSkyBlock which can be used to help set up the plugin.

To begin, you should run either `/is createworld <worldname>` or `/is setworld`.

**The createworld command**: This is the recommended option; this command will create a new world and set it as the main SkyBlock world for the plugin.

**The setworld command**: This command will set the world the sender is standing in as the main SkyBlock world for the plugin.

**The updatezone command**: This command will update any changes made within the designated island zone. The island zone is used to determine what all created islands will look like. To make an island zone for the first time, pick a world to build the island zone in and build your custom island. Then, in your config file, update the Island Zone and Zone World. To change Island Zone get the coordinates around your custom island and input them like so:
```yml
0: x1
1: y1
2: z1
3: x2
4: y2
5: z2
```
Then run the /is updatezone command.

That's it for setting up with commands! Now you can move on to detailed examples for using some of the more complex commands featured in RedSkyBlock: Like setting up [custom island templates](https://github.com/RedCraftGH/RedSkyBlock/wiki/Creating-Custom-Island-Templates).