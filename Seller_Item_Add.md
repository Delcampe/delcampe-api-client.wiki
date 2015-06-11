* When is it send ?
    * after a call of [addItemAuction()](addItemAuction), when the request is processed 
    * after a call of [addItemFixedPrice()](addItemFixedPrice), when the request is processed
    * when a fixed price item with quantity > 1 is sold

* The reception of this notification can be tested by calling [testNotification()](testNotification)

* When a fixed price item with quantity > 1 is sold, a new item (with a new id_item) is created, with Quantity = quantity - quantity sold. The new version of this notification includes the tag <id_parent>, giving you the id_item of the initial item. 

### Example (old version)
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-06-15T15:19:21+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Add</Notification_Type>
    <Notification_Data>
      <id_item>8594429382</id_item>
      <personal_reference>MyPersonalReference</personal_reference>
    </Notification_Data>
  </Delcampe_Notification>
```

### Example (new version, with `<id_parent>`)
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-06-15T15:19:21+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Add</Notification_Type>
    <Notification_Data>
      <id_item>8594429382</id_item>
      <personal_reference>MyPersonalReference</personal_reference>
      <id_parent>5624142948</id_parent>
    </Notification_Data>
  </Delcampe_Notification>