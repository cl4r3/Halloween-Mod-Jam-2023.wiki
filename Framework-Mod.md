The Tricks and Treats framework mod consists of three different components for authors to add to: **costumes**, **treats**, and **NPCs**. All three of these can be accessed by using [Content Patcher's](https://www.nexusmods.com/stardewvalley/mods/1915) [EditData](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide/action-editdata.md) action.

***

### Costume Data
Costume sets must have at least two out of three of the following items: hat, shirt, and pants. A single costume clothing item can consist of vanilla [clothing items](https://stardewvalleywiki.com/Tailoring) or clothing items added by [JSON Assets](https://github.com/spacechase0/StardewValleyMods/blob/develop/JsonAssets/docs/author-guide.md).

(Important: Clothing created via Content Patcher or Fashion Sense **will not work** as a costume item!)

The following is an example of a costume set added via Content Patcher, [adapted](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/CostumeData.json) from the example mod.
```
"Changes": [
  {
      "LogName": "Adding Goblin costume set",
      "Action": "EditData",
      "Target": "Mods/ch20youk.TaTData.Costumes",
      "Entries": {
        "Goblin": {
          "Hat": "Goblin Mask",
          "Top": "TaT.goblin-shirt",
          "Bottom": "TaT.goblin-pants",
      },
   }
]
```
**Notes**
* `Target`: Must be `"Mods/ch20youk.TaTData.Costumes"` exactly.
* `Goblin`: A required field defining the costume set name.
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
      "LogName": "Adding two new treat items",
      "Action": "EditData",
      "Target": "Mods/ch20youk.TaTData.Treats",
      "Entries": {
        "Maple Bar": {
          "HalloweenOnly": false,
          "Flavors": [ "sweet", ],
        },
       "TaT.raisins": {
          "HalloweenOnly": true,
          "Universal": "hate",
        },
   }
]
```
**Notes**
* `Target`: Must be `"Mods/ch20youk.TaTData.Treats"` exactly.
* `Maple Bar` or `TaT.raisins`: A required field containing the in-game name of the hat in this costume set. [Maple Bar](https://stardewvalleywiki.com/Maple_Bar) is a vanilla item, so in this case, the in-game name is the same as the display name.[TaT.raisins](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Objects/Raisins/object.json#L2), on the other hand, is an item added via JSON Assets, so its in-game name is the "Name" field from the JA file.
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
      "LogName": "Adding NPC data for Leah",
      "Action": "EditData",
      "Target": "Mods/ch20youk.TaTData.NPCs",
      "Entries": {
        "Leah": {
          "Roles": [ "candygiver", "candytaker", "trickster", ],
          "LovedTreats": [ "TaT.raisins", "healthy", "gourmet" ],
          "NeutralTreats": [ ],
          "HatedTreats": [ "fatty", "salty" ],
          "TreatsToGive": [ "TaT.ghost-meringue", ],
          "PreferredTricks": [ "paint", ],
        },
    }
]
```
**Notes**
* `Target`: Must be `"Mods/ch20youk.TaTData.Costumes"` exactly.
* `Leah`: A required field defining the name of the NPC you're adding info for.
* `Roles`: A required field that contains a list of different roles the NPC can take on during trick-or-treating.
* * A `"candygiver"` villager will hand out candy to the player if the player is wearing a full costume set.
* * A `"candytaker"` villager can receive Spirit's Eve treats from the player on Spirit's Eve.
* * A `"trickster"` villager will play a Spirit's Eve trick on the player if given a hated treat.
* * An `"observer"` villager will not take part in trick-or-treating at all, but can still have special dialogue keys for the event. 
* `LovedTreats`: A required field with a list of Spirit's Eve treats that the NPC loves. The list can contain either vanilla or custom treat items, but they must be listed using the in-game names. The list can also contain flavors, meaning an NPC will love all items with that flavor. Any items in the list that are not found in TreatData as a treat's display name will be discard from the NPC's treat tastes.
* `NeutralTreats`: A required field with a list of Spirit's Eve treats that the NPC is neutral towards.
* `HatedTreats`: A required field with a list of Spirit's Eve treats that the NPC hates.
* `TreatsToGive`: A required field for `"candytaker"` NPCs only. Only the in-game names of treat items are valid entries for this list. Any other entry, including flavor names, will be discarded. If multiple items are listed, the NPC will give a random treat from among the list. If this field is empty, the NPC will give a Maple Bar by default, or Candy Corn if the Pelican Town example pack is installed.
* `PreferredTricks`: A required field for `"trickster"` NPCs only. This should be a list comprised of options below. If more than one option is in the list, the trickster will play a random trick from the options listed.
* * `"egg"`: The NPC will steal a random non-important item from the player and replace it with an Egg (or a Rotten Egg if the example pack is installed). The player can get their items back from the treasure chest at the end of the Spirit's Eve maze at night.
* * `"paint"`: The NPC will cover the player in "paint", changing their skin color to a brightly-colored option for the rest of the day. (The "paint" will wash off the next day and the player's skin tone will return to its original color.)
* * `"all"`: The NPC will choose randomly from all valid tricks. This is also the default behavior if no tricks are listed.
