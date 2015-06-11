* When is it sent ?
    * after a call of [addItemAuction()](addItemAuction), when the request is processed and there was an error in the processing of all the images of the item
    * after a call of [addItemFixedPrice()](addItemFixedPrice), when the request is processed and there was an error in the processing of all the images of the item 

* There can be an error in the processing of your images when, for example, the url of the image is not correct.
* This notification is only sent when there is an error on ALL the images of the item. This item will never be published. You will have to re-send this item with the correct images 

* If you send an item with 3 images, and there is an error on one or two images, you will not receive the notification because your item will be published on the website with the non-error image(s) 

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-06-15T15:19:21+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Add_Error_Image</Notification_Type>
    <Notification_Data>
      <personal_reference>MyPersonalReference</personal_reference>
    </Notification_Data>
  </Delcampe_Notification>
```