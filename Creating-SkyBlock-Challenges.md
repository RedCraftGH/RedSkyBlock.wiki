Challenges are a great way to help new players learn the ropes of SkyBlock AND give some of the more advanced players some extra things to do. Fortunately, RedSkyBlock now supports custom challenges and it comes with a few built-in challenges to get you started. Not only that but creating and implementing a new challenge is SUPER easy.

To get started, open your config.yml file and scroll down to the Challenges area. There, you should see a list of 10 challenges that are all built-in to the plugin.
```yaml
Challenges:
  easy:collect:4:0:64:Cobble Generator:
    repeating: false
    rewards:
      - 5 value
  easy:collect:173:0:5:Coal Collector:
    repeating: false
    rewards:
      - 5 value
      - "173:0:5"
  easy:collect:17:0:5:Lumberjack:
    repeating: false
    rewards:
      - 10 value
  easy:add:1:0:0:Team Player:
    repeating: false
    rewards:
      - 10 value
      - "264:0:1"
  intermediate:collect:296:0:32:Farmer:
    repeating: false
    rewards:
      - 20 value
  intermediate:collect:57:0:5:Diamonds!!!:
    repeating: false
    rewards:
      - 30 value
  advanced:collect:12:0:10:Sand Man:
    repeating: false
    rewards:
      - 40 value
  advanced:collect:52:20:1:Golem Maker:
    repeating: false
    rewards:
      - 75 value
  advanced:collect:81:0:64:Cactus Farmer:
    repeating: false
    rewards:
      - 40 value
  advanced:collect:4:0:2000:Cobble Champion:
    repeating: false
    rewards:
      - 35 value
```

If you look closely, you can see that the first part of each challenge distinguishes the challenge's **difficulty**. There are 3 values for difficulty currently: easy, intermediate, and advanced. Of course, the difficulty is only visual and will not affect gameplay.

Then, the second part of the challenge distinguishes the **type** of challenge. There are two types of challenges right now with many more coming in the future. The two types right now are _collect_ and _add_. Collect challenges require players to get a certain number of an item in their inventory to complete the challenge. Add challenges require players to add players to their island to complete the challenge.

The third part of the challenge depends on the type of challenge. If the challenge is an add challenge then the third part is the amount of members that must be added to the island to complete the challenge. If the challenge is a collect challenge then the third part is the id of the item that must be collected.

The fourth part also depends on the type of challenge. If the challenge is an add challenge then the fourth part is always 0. If the challenge is a collect challenge then the fourth part is the meta or damage of the item that must be collected.

The fifth part, similarly, depends on the type of challenge. If an add challenge then this is always 0. If a collect challenge then this number is the amount of items that must be collected in order to complete the challenge.

The sixth part is very simple! It's just the name of the challenge!

Let's take a look at all of this put together: `difficulty:type:id:meta:amount:name:`.

Underneath each challenge, there are two other parts: rewards and repeating.

Repeating is very simple, make this true if you would like players to be able to complete this challenge infinitely and make this false if you would like players to only be able to complete this challenge once.

Rewards is also pretty simple! There are two types of rewards: value rewards and item rewards. For a value reward simply specify a number followed by "value" like this: `10 value` This would give the player's island +10 value after completion. The item rewards go like this: The first part is id, the second part is meta or damage, and the third part is the amount of this item to give the player. Like this, `id:meta:amount`. You can have as many rewards per challenge as you'd like, just follow the format.

Here is what a completed challenge should look like:
`easy:collect:4:0:64:Cobble Generator:
    repeating: false
    rewards:
      - 5 value`

Awesome! Now your players have some challenges to complete! Now, you know all you need to know about SkyBlock, but you should still go take a look at the [Admin Commands](https://github.com/RedCraftGH/RedSkyBlock/wiki/Admin-Commands) to see what is possible.