### Config.yml
* [Configuration](https://www.spigotmc.org/wiki/bossshoppro-configuration/)
#### Default Config file settings.

Code | Comment|
--- | --- |
`EnableSigns: true`| Enable or Disable the signs.
`MainShop: <Shopname>`| The name of your main shop. When command `/bossshop` or `/shop` is executed.
`HideItemsPlayersDoNotHavePermissionsFor: false`| Hides the shop items if players don't have permission.
`CanPlayersSellItemsWithGreaterEnchants: false`| Players can sell items with High enchants (any level beyond Minecraft Survival).
`EnableTransactionLog: false`| Transactions will be logged in a TransactionLog file.
`SearchSubfoldersForShops: false`| BossShop will search children folders of the '/shops' directory for shop files.
`AllowUnsafeEnchantments: false`| Players can use any Enchantment reward with any level to any item.
`AllowSellingDamagedItems: false`| Damage Weapons, Tools, and Armor will be ignored when selling.
`CheckStackSize: true`| Players can receive any itemstack with an amount up to 64. We recommend to keep this setting set on true to prevent players from enchanting multiple tools, weapons and armor at once.
`InventoryFullDropItems: true`|Purchase items which do not fit into Player's inventory will be dropped on the ground.
`ClickDelay: 200`| Delay in milliseconds between successful clicks in order to prevent click spam.
`Warnings: 1`| Here you can define the amount of warnings the player will get before being kicked for clickspam.
`ForgetTime: 5000`| After the given time in milliseconds the plugin will forget offensive clickspam of a player. Note: When a player leaves the server his clickspam is forgotten too.
`AsynchronousActions: false`| If enabled all economy related shopitem actions are executed in asynchronous tasks and do not affect the performance of the main server thread. This feature is helpful if you are for example working with MySQL based currencies: When having external databases connected it might take some time until those respond. In that case in order to harm server performance you can enable this feature.
`MaxLineLength: 42` |The maximum amount of characters in a lore line before it gets cut into multiple lines. Set the value to '-1' if you never want lines to be split.

