StatShops may be a bit confusing to new administrators. Therefore this page will help you to understand the main principles and how to manage your shops, discounts and limits.

# Shops
Of course, this plugins purpose is to create multiple shops and allow users to use them. It is important to understand that a shop is not a Villager with a custom GUI that opens when right clicking it. The shops you create are only the GUI. You can open them via command (/shops open <flatname>) or bind them to a Citizens NPC as a trait to open it with a right click.
To create a shop you can run `/shops editor` and select the "Shops" icon. On the bottom right you can find a button to create a new Shop. If there is only one shop type provided (chest inventory based shop as default) you will be asked for a name in the minimessage format directly. Otherwise you first have to pick a shop type (there might be villager gui based shops in future updates).
Now your shop is successfully created. Click it in the shops list menu and the editor will open a new menu with settings for your shop. Here you can provide permissions, a display icon, change the name and open the shop entry editor where you can setup the items that players are supposed to trade.

# Tags (Apply Limits and Discounts)
You might have seen already that discounts and limits are separate objects just like shops. Discounts will lower the buy price and raise the sell price for all items they are applied to. Limits restrict trading with a certain value until their cooldown has expired for all items they are applied to.
To apply limits and discounts to shops and shop entries, StatShops provides a tag system. Each object can have as many tags (simple Strings like hashtags on instagram) as they want. If a shop entry or its shop have at least one common tag with a limit or a discount, the limit or discount will be applied to the according shop entry. The UUID of the shop/shop entry serve as tag by default, which allows you to use the "Apply Discount" option in the editor to directly add the shops/shop entries UUID to discount tags.

Lets say you want a Christmas discount for some of your shop items. Therefore, you would simply create a discount in the discount section of the editor and add the tag "christmas". Now, add the tag "christmas" to all shops if you want to discount all shop items from this shop or to single shop items if you want to only discount them.

# Setup Shop Entries (Shop Items)

Every Shop has a list of shop entries, that will be rendered in the GUI once the shop will be opened. This includes simple static entries that do nothing at all, the "Previous Page" and "Next Page" buttons and trade items.
To edit entries, open the shop menu and click on "Edit Shop Entries". A Menu similar to your shop will open with additional buttons in the highest row of your player inventory.
To navigate pages you have to use the buttons in the lower row

