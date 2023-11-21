Treat Data can be added to the game by making a Content Patcher EditData action with the Target `Mods/TricksAndTreats.Treats`. A treat entry assigns Spirit's Eve treat properties to an existing edible item. This treat item can be either a vanilla [edible item](https://stardewvalleywiki.com/Cooking) or an edible item added by [JSON Assets].(https://github.com/spacechase0/StardewValleyMods/blob/develop/JsonAssets/docs/author-guide.md).

(Note: Items created via Content Patcher *should* work okay in theory, but JSON Assets is recommended.)

## Template
The following is a template for NPC data added via Content Patcher. For an example, see the [example mod](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/TreatData.json).
```
"Changes": [
  {
      "LogName": "Adding a custom treat item",
      "Action": "EditData",
      "Target": "Mods/TricksAndTreats.Treats",
      "Entries": {
        "(Treat Name)": {
          "HalloweenOnly": false,
          "Universal": "love",
          "Flavors": [ "sweet", "joja" ],
        },
   }
]
```
## Fields
* `(Treat Name)`: A required field containing the in-game name of the hat in this costume set. [Maple Bar](https://stardewvalleywiki.com/Maple_Bar) is a vanilla item, so in this case, the in-game name is the same as the display name. [TaT.raisins](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Objects/Raisins/object.json#L2), on the other hand, is an item added via JSON Assets, so its in-game name is the "Name" field from the JA file.
* `HalloweenOnly`: A required field that determines whether or not an item can only be handed out on Spirit's Eve, and can be either `true` or `false`. If `true`, the player will be unable to give this item to NPCs on any date other than Fall 27. If `false`, the player can give the item as a gift any time of year. There is no double-check for whether an item is vanilla or not, so remember to use `true` carefully, as it will restrict an item to Spirit's Eve only without fail.
* `Flavors`: An optional field containing list of flavor attributes that the item has, similar to Movie Concession items. Each NPC can have different flavors they prefer, so this is a broad way of assigning treat tastes for a set of items. The options are `"sweet"`, `"sour"`, `"salty"`, `"hot"`, `"gourmet"`, `"candy"`, `"healthy"`, `"joja"`, and `"fatty"`, and the list of flavors for one treat item can contain anywhere from zero of these flavors to all of them. (You can even add flavors of your own by simply using them in an item's `Flavors` field, and then using that same flavor for some characters in NPC Data as well.)
* `Universal`: An optional field that sets whether this item is a universal `"love"`, `"neutral"`, or `"hate"` for all villagers. This field will override the `Flavors` field, so it is recommended to use either `Flavors` or `Universal`, but not both. NPCs' treat tastes can specify items by names as well, but that takes place in NPC Data.

## Treat Tastes
When it comes to determining how an NPC will react to a treat, the logic is designed to be similar to the way gift tastes and movie concession tastes work in the base game, in that `Item-Specific Tastes > Flavor Tastes > Universal Tastes` and `Hated > Neutral > Loved`. Please note that gift tastes from the base game are **ignored** when it comes to Spirit's Eve treats, even if the item is not a HalloweenOnly item.
Below is a step-by-step explanation of the [ gift taste logic](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/source/TricksAndTreats/Framework/Treats.cs#L126) as it is checked, in order.
1. Check if this NPC has this item listed in their HatedTreats, in which case they hate it.
2. Check if this NPC has this item listed in their NeutralTreats, in which case they are neutral towards it.
3. Check if this NPC has this item listed in their LovedTreats, in which case they are neutral towards it.
4. Check if this treat is universally hated, in which case this NPC hates it.
5. Check if this treat is universally neutral, in which case this NPC is neutral towards it.
6. Check if this treat is universally loved, in which case this NPC loves it.
7. Check if this NPC has this flavor listed in their HatedTreats, in which case they hate it.
8. Check if this NPC has this flavor listed in their NeutralTreats, in which case they are neutral towards it.
9. Check if this NPC has this flavor listed in their LovedTreats, in which case they love it.
10. If none of the above are true and we've reached this point, then the NPC will automatically be neutral towards it.
