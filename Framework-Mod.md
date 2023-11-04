The Tricks and Treats framework mod consists of three different components for authors to add to: **costumes**, **treats**, and **NPCs**. All three of these can be accessed by using [Content Patcher's](https://www.nexusmods.com/stardewvalley/mods/1915) [EditData](https://github.com/Pathoschild/StardewMods/blob/develop/ContentPatcher/docs/author-guide/action-editdata.md) action.

### Costume Data
Costume sets must have at least two out of three of the following items: hat, shirt, and pants. A single costume clothing item can consist of vanilla [clothing items](https://stardewvalleywiki.com/Tailoring) or clothing items added by [JSON Assets](https://github.com/spacechase0/StardewValleyMods/blob/develop/JsonAssets/docs/author-guide.md).

(Important: Clothing created via Content Patcher or Fashion Sense **will not work** as a costume item!)

The following is an example of a costume set added via Content Patcher, [adapted](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/CostumeData.json) from the example mod. The following section contains notes about important fields.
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
