# Add an item for sale

* Choose the parameter values for the item to be added. 
    * Choose a category : you can retrieve the category list from [getCategoryList()](getCategoryList)
    * Choose if it's a fixed price or an auction, discover the wanted params with
        * [getFieldsNamesForItemAuction()](getFieldsNamesForItemAuction)
        * [getFieldsNamesForItemFixedPrice()](getFieldsNamesForItemFixedPrice)

* Send your item 
    * [addItemAuction()](addItemAuction) if it's an auction
    * [addItemFixedPrice()](addItemFixedPrice) if it's a fixed price 

Now, your item is in a queue. It will be added on the Delcampe's website soon. You will be informed by the Delcampe service when your item will be processed and added on the marketplace. 

  * [[Notifications Seller_Item_Add]]

So, check how to [Manage the notifications parameters](Common Process#Manage_my_notifications_parameters)

# How to retrieve an item previously added on the website?

> With [/item](ItemPost) you can provide a personal reference. This reference is provided in the Notifications [[Seller_Item_Add]]. As the id of the item is also provided, you can now merge this info.

If you miss it, you can search for it with [/item/auction/closed](ItemAuctionClosed), [/item/fixedprice/closed](ItemFixedPriceClosed), [/item/auction/opened](ItemAuctionOpened), [/item/fixedprice/opened](ItemFixedPriceOpened)

# My item is online but I want to make a change on it

  * Call [/item/1234](ItemPut) with PUT request method to modify some fields. Be careful : some fields cannot be changed if a first bid has been made.

# There is a bid on my auction 

When it happens, a notification [[Seller_Item_FirstBid]] is sent to you by the Delcampe Service. It's important for you to catch it and process it on your side if your item is already on sale on another place than the Delcampe Website. Indeed, as you have a bidder, you have a potential winner, and you cannot withdraw your item.

If you cannot manage this feedback, you must leave the exclusive sale of that object to Delcampe.

# End of a fixed price sale

It is the easiest situation, a member of Delcampe website has accepted your price, the service sends you a notification [[Seller_Item_Close_Sold]]

You can use the API to retrieve the list of all your sold items [/item/fixedprice/closed/sold](ItemFixedPriceClosedSold)

# Manage my notifications parameters

There are many notification types. You can retrieve the full list with [/notification](Notifications).

These notifications are sent by email and/or by CURL.

If you decide to use the API to manage your sales, the curl notification is the best way to handle feedbacks.

The most common and easiest use is to set the URL when the Service should send these notifications.
If you also want to receive notifications by mail, please choose a different email address than the one used in your seller's account. You can do it by using [/notification/settings](NotificationSettingsPost)

Note : the recipient is defined by the notification settings of the owner of the items, this is not based on the sender

As the email address is a preconfigured target, the owner will receive an email for each item sent for instance.

# How to choose a Delcampe Category for my items?

Like on the website, items should be linked to a category. In your item data to be sent you need to provide a valid category id. To know the list you can call [/category](Category) which returns a list of [[ResponseCategory]].