Tricks And Treats adds several new dialogue keys that NPCs will use during certain trick-or-treating interactions. All of these dialogue keys have default options, so any NPCs without their own versions of these dialogues will use the default one instead.
## Candytaker Dialogue
* `loved_treat` - What the NPC says when they receive a treat they love.
* `neutral_treat` - What the NPC says when they receive a treat they are neutral towards.
* `hated_treat` - What the NPC says when they receive a treat they hate.
## Candygiver Dialogue
* `give_candy` - What the NPC says when they give the player a treat.
  * Note: The NPC will automatically give one of their `PreferredTreats` along with this dialogue, so you do not have to add the items to give manually in the dialogue itself.
## Trickster Dialogue
All small tricks (`steal`, `paint`, `maze`, `mystery`, `nickname`) have their own "before" and "after" dialogue keys, eg. `before_steal`, `after_maze`, etc.
* `before_{trick}` - The NPC will say this immediately after saying their `hated_treat` dialogue.
* `after_{trick}` - What the NPC will say immediately after playing the trick.
## Costume Dialogue
* `costume_react-{costume set name}` - The NPC will speak this dialogue if the player is wearing the given costume set (as defined in Costume Data). When the framework mod looks for a matching dialogue key, it will make the costume set name lowercase and replace any spaces with underscores, eg. `costume_react-alien`, `costume_react-stone_golem`, etc.
## Other Dialogue
* `not_candytaker` - What an NPC who does not have the candytaker role says when the player offers them candy.
* `house_prank` - A conversation topic that will be active on Fall 28 if the player has their house TP'ed or egged.