* When is it sent ?
    * after a call of [updateItem()](updateItem), when the request is processed 

* The reception of this notification can be tested by calling [testNotification()](testNotification)

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-05-27T14:23:23+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Update</Notification_Type>
    <Notification_Data>
      <id_item>6592512738</id_item>
      <personal_reference>MyPersonalReference</personal_reference>
    </Notification_Data>
  </Delcampe_Notification>
```