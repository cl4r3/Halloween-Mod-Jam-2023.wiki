Costume Data can be added to the game by making a Content Patcher EditData action with the Target `Mods/TricksAndTreats.Costumes`. Costume sets must have at least two out of three of the following items: hat, shirt, and pants. A single costume clothing item can be either a vanilla [clothing item](https://stardewvalleywiki.com/Tailoring) or a clothing item added by [JSON Assets](https://github.com/spacechase0/StardewValleyMods/blob/develop/JsonAssets/docs/author-guide.md).

(Note: Clothing created via Content Patcher or Fashion Sense **will not work** as a costume item!)

## Template
The following is a template for NPC data added via Content Patcher. For an example, see the [example mod](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/main/%5BTaT%5D%20Pelican%20Town/%5BCP%5D%20TaT%20Pelican%20Town/Data/CostumeData.json).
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

## Fields
* `(Costume set name)`: A required field defining the costume set name, eg. `Alien`.
* `Hat`: An optional field declaring the in-game name of the hat in this costume set. [Goblin Mask](https://stardewvalleywiki.com/Goblin_Mask) is a vanilla item, so in this case, the in-game name is the same as the display name.
* `Top`: An optional field declaring the in-game name of the top item in this costume set. [This item](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Shirts/Goblin's%20Shirt/shirt.json#L2) was added via JSON Assets, so its in-game name is the "Name" field from the JA file.
* `Bottom`: An optional field declaring the in-game name of the bottom item in this costume set. [This item](https://github.com/cl4r3/Halloween-Mod-Jam-2023/blob/5df1cf7d8a8d14ee7826aa9d95ad5765e2f2724a/%5BTaT%5D%20Pelican%20Town/%5BJA%5D%20TaT%20Pelican%20Town/Pants/Goblin's%20Pants/pants.json#L2) was also added via JSON Assets.
* Again, while `"Hat"`, `"Top"`, and `"Bottom"` are technically optional fields, a costume set entry requires at least two out of the three.