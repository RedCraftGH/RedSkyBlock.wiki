The RedSkyBlock config is a great tool. One that you can use to change how RedSkyBlock functions on your server. There are a great many options and customizations to be made within the config. To get started, find the plugin_data folder of your Pocketmine server.

Once you have located the correct folder, find the RedSkyBlock folder within that folder. Inside of the RedSkyBlock folder you should find two files: Config.yml and SkyBlock.json. You will only ever need to enter the config.yml file. It is not recommended to edit anything inside of the SkyBlock.json file or the Players data directory as it is maintained by the plugin and any changes could result in the plugin breaking and potential damage to your server. Open the config.yml file.

Make sure to read the comments above each value in the config file. These comments will inform you of what each value does and how it can be changed.

Here is a list of things you can change within the config file:
* Version: This helps the plugin determine if the correct config version is being used. DO NOT CHANGE!
* Spawn World: The world in which players spawn when first joining the server.
* Generator Ores: These values determine what ores will be generated when lava and water mix. Use the format ID:PERCENT when adding new ores. All Percent values must add up to 100.
* Starting Items: These values determine what items a player will receive when they first create their island. Use the format ID:META:AMOUNT when adding new items.
* Island Zone: These values contain the first and second set of coordinates that the plugin uses to determine the island zone.
* Zone World: This is the world that the plugin checks for an island zone in.
* Island Interval: This value controls the distance (in blocks) between each created island.
* Island Size: This value sets the boundary size of newly created islands.
* Island Spawn Y: This value controls the Y value at which players will spawn when first creating their island. (NEEDS TO BE CHANGED DEPENDING ON THE HEIGHT OF YOUR ISLAND)

Once you have made all of the edits you'd like, save the file. Now you're ready to log on to your server, where you can continue [setting up the plugin using commands](https://github.com/RedCraftGH/RedSkyBlock/wiki/Setting-up-with-Commands).
