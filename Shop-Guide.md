# Shop Guide
***
### General Information
Shops are the main aspect of DisplayShops. These shops can be used to sell, purchase, obtain, give, or even take items.
***
### Shop Creation
To create a shop, the shop creation item must first be obtained. The creation item can be obtained through the following methods:
* **/ds buy -** `Purchases a shop creation item from the server via command and charging the player the configurable price found in the configuration labeled as "creation-item-price". The user must also have the "displayshops.buy" permission to use this command.`
* **/ds give {player} 1 -** `This command requires the permission "displayshops.give"; however, when {player} is replaced with the player's user name, they will obtain 1 shop creation item in their inventory or near their location if their inventory is full.`

Once the player has a shop creation item, the next step is to simply place the item on the ground. This will then create a new shop that will request an item to complete the setup.

To complete the process, hold the item for sale in hand and **SNEAK + RIGHT-CLICK** the base-block of the shop to set a shop item. Keep in mind that the shop will take the full stack and use the entire stack as a single unit. This means that if a player sets 64 Oak Wood Planks as the shop item, a user can only purchase 64 per unit. This unit stack size can be adjusted through the edit menu.

To access the edit menu of a shop, a user must be an assistant or owner of the shop. As long as access is permitted to the user, the user can simply **SNEAK + CLICK** the base-block of the shop to open the management menu. Assistants will be able to do **ANYTHING** to the shop **EXCEPT** delete it. Owners of the shop or Admins are the only valid entities that have the ability to perform the delete action.
***
### Shop Customization (Per-Shop)
Each shop can be fully customized to its owner's style, needs, and wants. The most drastic customizable features include the base-block selection and description. Below please find all available customizable features found inside the shop's edit menu:
* **Balance Management -** `This option allows a suitable player to generally manage the shop's currency so that the shop has the ability to purchase items from the investor, similar to a vending machine's functionality. A suitable player must also withdraw currency from the balance every so often to keep the balance in check and prevent it from reaching the maximum value.`
* **Base-Block Selection -*** `This option opens a secondary interface to allow a suitable player to adjust the visual base block of the shop, personalizing it and adding a bit of spice to its visual style!`
* **Stock Management -** `This option works similarly to the balance management option; however, instead of a balance it is the full unit stock. This controls the number of items the shop has available to be purchased. Stocks are NOT UNLIMITED unless they are set through the command to -1 and are Admin Shops.`
* **Limit Management -** `This option controls how many times players globally can purchase or sell from the shop. Setting either limit to -1 will disable the limitation feature.`
* **Shop Item Management -** `This option handles the shop item alongside the trade item. The shop item is the item being sold by the shop in the form of units. A single unit is the EXACT same as the shop item, including stack size. The trade item is similar; however, this is considered as the currency the shop wants for the shop item-unit.`
* **Price Management -** `This option is self-explanatory allowing modification toward the buy/sell price per unit. It also allows the toggling of Dynamic Prices, these simply raise the prices based on transaction popularity in a period of time. Dynamic Prices can also be manually reset.`
* **Deletion -** `This option deletes the shop if the user has access to do so.`