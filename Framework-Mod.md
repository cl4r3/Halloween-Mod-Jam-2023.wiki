The Tricks and Treats framework mod consists of three different components for authors to add to: **costumes**, **treats**, and **NPCs**. All three of these can be accessed by using [Content Patcher's](https://www.nexusmods.com/stardewvalley/mods/1915) [EditData](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide/action-editdata.md) action.

***

### Costume Data
Costume sets must have at least two out of three of the following items: hat, shirt, and pants. A single costume clothing item can consist of vanilla [clothing items](https://stardewvalleywiki.com/Tailoring) or clothing items added by [JSON Assets](https://github.com/spacechase0/StardewValleyMods/blob/develop/JsonAssets/docs/author-guide.md).

(Important: Clothing created via Content Patcher or Fashion Sense **will not work** as a costume item!)

The following is an example of a costume set added via Content Patcher, [adapted](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/CostumeData.json) from the example mod.
```
"Changes": [
  {
      "LogName": "Adding custom costume set",
      "Action": "EditData",
      "Target": "Mods/TricksAndTreats.Costumes",
      "Entries": {
         "(Costume set name)": {
          // Need at least two of the following
          "Hat": "(hat name)", // In-game name, NOT display name
          "Top": "(top name)", // In-game name, NOT display name
          "Bottom": "(pants name)", // In-game name, NOT display name
      },
   }
]
```
**Notes**
* `Target`: Must be `"Mods/TricksAndTreats.Costumes"` exactly.
* `(Costume set name)`: A required field defining the costume set name, eg. `Alien`.
* `Hat`: An optional field declaring the in-game name of the hat in this costume set. [Goblin Mask](https://stardewvalleywiki.com/Goblin_Mask) is a vanilla item, so in this case, the in-game name is the same as the display name.
* `Top`: An optional field declaring the in-game name of the top item in this costume set. [This item](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Shirts/Goblin's%20Shirt/shirt.json#L2) was added via JSON Assets, so its in-game name is the "Name" field from the JA file.
* `Bottom`: An optional field declaring the in-game name of the bottom item in this costume set. [This item](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Pants/Goblin's%20Pants/pants.json#L2) was also added via JSON Assets.
* Again, while `"Hat"`, `"Top"`, and `"Bottom"` are technically optional fields, a costume set entry requires at least two out of the three.

***

### Treat Data
A treat entry assigns Spirit's Eve treat properties to an existing edible item. This treat item can be either a vanilla [edible item](https://stardewvalleywiki.com/Cooking) or an edible item added by [JSON Assets].(https://github.com/spacechase0/StardewValleyMods/blob/develop/JsonAssets/docs/author-guide.md).

(Note: Items created via Content Patcher *should* work okay in theory, but JSON Assets is recommended.)

The following are two examples of treat items added via Content Patcher, [adapted](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/TreatData.json) from the example mod.
```
"Changes": [
  {
      "LogName": "Adding a custom treat item",
      "Action": "EditData",
      "Target": "Mods/TricksAndTreats.Treats",
      "Entries": {
        "(Treat Name)": { // In-game name, NOT display name
          "HalloweenOnly": false, // If false, can only give this item to villagers on Spirit's Eve
          "Universal": "love", // Optional. Valid values are love, neutral, or hate. Will override any other taste info listed below
          // Valid flavors: "sweet", "sour", "salty", "hot", "gourmet", "candy", "healthy", "joja", "fatty"
          "Flavors": [ "sweet", "joja" ], // Optional. Flavors associated with this item
          // No Universal or Flavors -> universal neutral
        },
   }
]
```
**Notes**
* `Target`: Must be `"Mods/TricksAndTreats.Treats"` exactly.
* `(Treat Name)`: A required field containing the in-game name of the hat in this costume set. [Maple Bar](https://stardewvalleywiki.com/Maple_Bar) is a vanilla item, so in this case, the in-game name is the same as the display name. [TaT.raisins](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Objects/Raisins/object.json#L2), on the other hand, is an item added via JSON Assets, so its in-game name is the "Name" field from the JA file.
* `HalloweenOnly`: A required field that determines whether or not an item can only be handed out on Spirit's Eve, and can be either `true` or `false`. If `true`, the player will be unable to give this item to NPCs on any date other than Fall 27. If `false`, the player can give the item as a gift any time of year. There is no double-check for whether an item is vanilla or not, so remember to use `true` carefully, as it will restrict an item to Spirit's Eve only without fail.
* `Flavors`: An optional field containing list of flavor attributes that the item has, similar to Movie Concession items. Each NPC can have different flavors they prefer, so this is a broad way of assigning treat tastes for a set of items. The options are `"sweet"`, `"sour"`, `"salty"`, `"hot"`, `"gourmet"`, `"candy"`, `"healthy"`, `"joja"`, and `"fatty"`, and the list of flavors for one treat item can contain anywhere from zero of these flavors to all of them.
* `Universal`: An optional field that sets whether this item is a universal `"love"`, `"neutral"`, or `"hate"` for all villagers. This field will override the `Flavors` field, so it is recommended to use either `Flavors` or `Universal`, but not both. NPCs' treat tastes can specify items by names as well, but that takes place in NPC Data.
* (See a full explanation of how treat tastes work here.)

***

### NPC Data
A single entry for this component contains information about how an individual NPC will behave during trick-or-treating.

(Important: Multiple entries for the same NPC will cause the mod to crash, so there can only be one entry for each NPC, across all content packs.)

The following is an example of NPC data added via Content Patcher, [adapted](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/NPCData.json) from the example mod.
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

#### Custom Mazes
When a trickster NPC plays the "maze" trick, the trick will use the default maze which is provided by the framework mod. However, mod authors can also provide unique mazes for each NPC, such as the example content pack does for Krobus and Dwarf.
**To add a custom maze:**
1. [Create your maze in a custom map.](https://stardewvalleywiki.com/Modding:Maps#Custom_map)
2. Add the map property `MazeStart` to define the tile where the player should spawn when warped to the maze. The value should be `<tile X>` `<tile Y>` `<facing direction>`, such as in [this example](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/a889debe97810f7962cd40de72b961d3be70549a/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Assets/DwarfMaze.tmx#L6).
3. Add the map property MazeEnd to define the tile the player must reach to leave the maze. The value should be `<tile X>` `<tile Y>`, such as in [this example](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/a889debe97810f7962cd40de72b961d3be70549a/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Assets/DwarfMaze.tmx#L5).
4. Add the map to the game with the name `Custom_TaT_Maze-{NPC name}`, such as `Custom_TaT_Maze-Krobus`.
