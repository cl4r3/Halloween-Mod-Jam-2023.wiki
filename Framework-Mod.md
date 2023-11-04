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
* `Target`: Must be `"Mods/ch20youk.TaTData.Costumes"` exactly.
* `Goblin`: The costume set name.
* `Hat`: The in-game name of the hat in this costume set. [Goblin Mask](https://stardewvalleywiki.com/Goblin_Mask) is a vanilla item, so in this case, the in-game name is the same as the display name.
* `Top`: The in-game name of the top item in this costume set. [This item](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Shirts/Goblin's%20Shirt/shirt.json#L2) was added via JSON Assets, so its in-game name is the "Name" field from the JA file.
* `Bottom`: The in-game name of the bottom item in this costume set. [This item](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Pants/Goblin's%20Pants/pants.json#L2) was also added via JSON Assets.
