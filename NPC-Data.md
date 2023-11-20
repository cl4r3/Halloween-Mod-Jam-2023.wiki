A single entry for this component contains information about how an individual NPC will behave during trick-or-treating.

(Important: Multiple entries for the same NPC will cause the mod to crash, so there can only be one entry for each NPC, across all content packs.)

The following is a template for NPC data added via Content Patcher. For an example, see the [example mod](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/NPCData.json).
```
"Changes": [
  {
      "LogName": "Adding custom NPC data",
      "Action": "EditData",
      "Target": "Mods/TricksAndTreats.NPCs",
      "Entries": {
        "(NPC name)": { // In-game name, NOT display name
          "Roles": [
            "candygiver", // Will give player candy when spoken to (if wearing costume)
            "candytaker", // Can receive candy from player
            "trickster", // Will play trick on player if they don't like the treat they receive (so only valid if also candytaker)
            "observer" // Neither gives nor receives candy
          ],
          // Valid flavors: "sweet", "sour", "salty", "hot", "gourmet", "candy", "healthy", "joja", "fatty"
          // You can also add item names directly into list
          // All flavors/items are neutral unless otherwise specified
          "LovedTreats": [ "salty", "hot", ],
          "NeutralTreats": [ "TaT.specific-salty-treat" ], // In-game name, NOT display name
          "HatedTreats": [ "candy", ],
          "TreatsToGive": [ "TaT.candy-corn", "TaT.some-other-treat" ], // Candygivers only, optional. If candygiver, will randomly give one of these in list (items, not flavors)
          "PreferredTricks": [ "steal", "paint" ], // Tricksters only, optional. If trickster, will pull a random prank from within this list ("steal", "paint", "maze", "mystery", "nickname", or "all")
          // "steal": Take a random non-essential item from the player's inventory and replace it with an egg. The stolen item can later be retrieved from the chest at the end of the Spirit's Eve maze
          // "paint": "Throw a paint bomb" on the player, changing their skin tone to a bright, colorful one for the rest of the day
          // "maze": Warp the player into a maze that they then must find the exit to in order to return to their previous location. To use a custom maze, please see the documentation
          // "mystery": Wrap all Spirit's Eve treats in the player's inventory in identical packaging, making it hard to tell which treat is which
          // "nickname": Give the player a silly nickname for the rest of the day, which all other NPCs/menus/etc will then use
          // "all": Randomly choose from all of the above tricks
        },
    }
]
```
**Notes**
* `Target`: Must be `"Mods/TricksAndTreats.NPCs"` exactly.
* `(NPC Name)`: A required field stating the in-game name of the NPC you're adding info for.
* `Roles`: A required field that contains a list of different roles the NPC can take on during trick-or-treating.
  * A `candygiver` villager will hand out candy to the player if the player is wearing a full costume set.
  * A `candytaker` villager can receive Spirit's Eve treats from the player on Spirit's Eve.
  * A `trickster` villager will play a Spirit's Eve trick on the player if given a hated treat.
  * An `observer` villager will not take part in trick-or-treating at all, but can still have special dialogue keys for the event. 
* `LovedTreats`: A required field with a list of Spirit's Eve treats that the NPC loves. The list can contain either vanilla or custom treat items, but they must be listed using the in-game names. The list can also contain flavors, meaning an NPC will love all items with that flavor. Any items in the list that are not found in TreatData as a treat's display name will be discard from the NPC's treat tastes.
* `NeutralTreats`: A required field with a list of Spirit's Eve treats that the NPC is neutral towards.
* `HatedTreats`: A required field with a list of Spirit's Eve treats that the NPC hates.
* `TreatsToGive`: A required field for `"candytaker"` NPCs only. Only the in-game names of treat items are valid entries for this list. Any other entry, including flavor names, will be discarded. If multiple items are listed, the NPC will give a random treat from among the list. If this field is empty, the NPC will give a Maple Bar by default, or Candy Corn if the Pelican Town example pack is installed.
* `PreferredTricks`: A required field for `"trickster"` NPCs only. This should be a list comprised of options below. If more than one option is in the list, the trickster will play a random trick from the options listed.
  * `steal`: The NPC will steal a random non-important item from the player and replace it with an Egg (or a Rotten Egg if the example pack is installed). The player can get their items back from the treasure chest at the end of the Spirit's Eve maze at night.
  * `paint`: The NPC will cover the player in "paint", changing their skin color to a brightly-colored option for the rest of the day. (The "paint" will wash off the next day and the player's skin tone will return to its original color.)
  * `maze`: The NPC will warp the player into the middle of a maze. Once the player finds the exit, they will be returned to their previous position where they were warped from. To add a custom maze for an NPC, see the section below.
  * `mystery`: The NPC will wrap all the Spirit's Eve treats currently in the player's inventory in identical packaging, making it harder to know which treat they're giving to other NPCs.
  * `nickname`: The NPC will give the player a silly nickname that all other NPCs will use as well for the rest of that day. The player's original name will be restored the next day.
  * `all`: The NPC will choose randomly from all valid tricks. This is also the default behavior if no tricks are listed.

***

### Custom Mazes
When a trickster NPC plays the "maze" trick, the trick will use the default maze which is provided by the framework mod. However, mod authors can also provide unique mazes for each NPC, such as the example content pack does for Krobus and Dwarf.
**To add a custom maze:**
1. [Create your maze in a custom map.](https://stardewvalleywiki.com/Modding:Maps#Custom_map)
2. Add the map property `MazeStart` to define the tile where the player should spawn when warped to the maze. The value should be `<tile X>` `<tile Y>` `<facing direction>`, such as in [this example](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/a889debe97810f7962cd40de72b961d3be70549a/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Assets/DwarfMaze.tmx#L6).
3. Add the map property MazeEnd to define the tile the player must reach to leave the maze. The value should be `<tile X>` `<tile Y>`, such as in [this example](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/a889debe97810f7962cd40de72b961d3be70549a/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Assets/DwarfMaze.tmx#L5).
4. Add the map to the game with the name `Custom_TaT_Maze-{NPC name}`, such as `Custom_TaT_Maze-Krobus`.