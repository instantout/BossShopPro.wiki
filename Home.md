
![BossShopPro](https://i.imgur.com/NUACsL5.png)

***
## What is BossShopPro?
BossShopPro is a plugin which allows the creation of simple/advanced GUIs (That's up to you!). It allows creating infinite custom inventories with wonderful items, whose look, reward, price and conditions you can define. Features like a price discount for VIPs or serverpinging make every kind of GUI possible and can even be extended by Addons.
## How does it all work?
You set up your shops and menus once. That can either be done by hand or with a helpful tool that I wrote to make the setup easier.

#### Every shopitem in the shops has following values:
* A specific reward (there are many different types of rewards)
* A specific price (there are many different types of prices)
* An inventory location (Use 0 if you want the item to automatically pick the next empty slot)
#### Optional you can add following properties:
* A message that is sent to the player when he purchases the shopitem
* Conditions: When they are not fulfilled the shopitem will be hidden from the shop
* A special permission that players need in order to buy the shopitem
* More actions for different kinds of clicks (like for leftclick/rightclick/mousewheel)
## Features
* Infinite shops are possible
* Color code support (including bold etc.)
* [Placeholder and symbol support](https://github.com/instantout/BossShopPro/wiki/Placeholders) (refreshing live)
* Unbeatable anti-dupe protection
* Great performance: Loading all shops once on startup
* Display the balance or points of your players in live-time
* Messages are 100% configurable
* Economy and Points support
* Permissions based discounts and price-multipliers
* [Real-time serverpinging]()
* Optional: Log all player purchases in a Transactions.yml file
## Commands:
| Command | Comment
--- | ---
/shop|Opens the main shop
/shop <shop> [input]|Opens the named shop
/shop open <shop> <player> [input]|Opens named shop for the named player
/shop close <player>|Closes the inventory of the named player
/shop reload|Reloads the plugin, shops, configs and all installed addons
/shop read|Reads the item in the players main hand and prints out the itemdata required to reproduce that item in a shop
/shop simulate <player> <shop> <shopitem>|Simulates shop item click
* [Aliases:](https://www.youtube.com/watch?reload=9&v=Nx91izYeAOA&feature=youtu.be)
* `/bs`
* `/BossShop`
* You can remove the commands you don't want.
* You can give every shop its own commands.
## Permissions:
| Permission | Comment
--- | ---
`BossShop.open`|Allows opening all shops via sign/command
`BossShop.open.sign`|Allows opening all shops via sign
`BossShop.open.sign.<shopname>`|Allows to open the named shop via sign
`BossShop.open.command`|Allows opening all shops via command
`BossShop.open.command.<shopname>`|Allows to open the named shop via command
`BossShop.open.other`|Allows opening shops for other players
`BossShop.close`|Allows closing the currently opened inventory of a player via command
`BossShop.createSign`|Allows to create BossShop signs
`BossShop.reload`|Allows reloading the plugin
`BossShop.read`|Allows reading how any itemstack is built up
`BossShop.bypass`|Bypass the anti-click spam delay
