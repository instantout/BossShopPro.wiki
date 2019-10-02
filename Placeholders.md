***BossShopPro Supports [PlaceholderApi](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) (Automatically detected)***
***NOTE: Make sure [PlaceholderApi](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) is set up correctly when working with [PlaceholderApi](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) placeholders inside BossShopPro.***

---
**Where can I use placeholders?**
* Messages in messages.yml file
* ShopItems
  * MenuItem / Price item / Reward item
    * Name
    * Lore
    * Skull owner
  * Commands if RewardType is command/playercommand/opcommand
  * Shop name / shop page if RewardType is shop / shoppage
  * Message
* Maybe in a few more places

**Placeholders can NOT be used as item amount or item material type.**

Placeholder|Description
--|--|
`%player%` `%name%`| Player Name
`%displayname%`| Displayname of the player
`%balance%`| Players amount of money
`%balancepoints%`| Points of targeted p
`%world%`| Current world name player is in.
`%itemname%`| The displayname of the related item
`%amount%`| The amount of the displayed menu item.
`%material%`| The material name of the MenuItem (uses Vanilla names if you use the Language Utils library)
`%item_in_hand%`| The item in the players main hand. Plain material name: Useful for conditions.
`%shop%`| The name of the related shop
`%shopdisplayname%`| The displayname of the related shop
`%page%`| The current shop page the player is viewing (Tip: Use this in inventory titles)
`%maxpage%`| The highest page of the current shop
`%shopitemname%`| The name of the related item
`%price%`| Shows the price of the related shopitem (Even lists of items are well displayed here)
`%reward%`| Shows the reward of the related shopitem(Even lists of items are well displayed here)
`%left%`| Can be used in the Shopitem purchase message and displays what players have left from the pricetype after their purchase. In case of "PriceType: money" the placeholder would display the players new balance.
`%input%`| Latest input of the player. Check out [Input Wiki](https://www.spigotmc.org/wiki/bossshoppro-configuration/) -> Advanced options for more details about player input.

## Player Input
You can force players to input their own text or to select an online player. The input is stored and can be accessed using the "%input%" placeholder. Possible applications:
* Player menu: Select a player and then execute a certain action like kick/mute/ban/promote
* Command "completion": When players click a certain shopitem a command is executed which uses the player input
* Allow players to name the items they buy (by setting "name:%input%")
* Many more
That way it is possible to turn basically everything into a neat GUI: For example a Factions GUI can be created which players can use to claim areas or to promote other players (using input to enter the name of the player to promote).

**In order to force player input, simply add following lines to your shopitem:**
* <CODE>ForceInput: PLAYER/TEXT</CODE>
* <CODE>ForceInputMessage: 'any message'</CODE>

Placeholder|Symbol
--|--
`[<3]` | `❤`
`[*]` | `★`
`[]` | `✹`
`[o]` | `●`
`[v]` | `✔`
`[+]` | `♦`
`[x]` | `✦`
`[%]` | `♠`
`[%%]` | `♣`
`[radioactive]` | `☢`
`[peace]` | `☮`
`[moon]` | `☾`
`[crown]` | `♔`
`[note]` | `♩`
`[snowman]` | `☃`
`[tools]` | `⚒`
`[swords]` | `⚔`
`[warn]` | `⚠`
`[left]` | `←`
`[right]` | `→`
`[up]` | `↑`
`[down]` | ↓
`[block]` | █
`[and]` | `&` (helpful for using inside [PlaceholderApi](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders))
`[colon]` | `:`
`[hashtag]` | `#` (Alternative if # splits lines.)