* When is it sent ?
    * when the end time of an unsold item is reached
* The reception of this notification can be tested by calling [testNotification()](testNotification)

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-06-15T15:19:21+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Close_Unsold</Notification_Type>
    <Notification_Data>
      <id_item>5894326975</id_item>
      <personal_reference>MyPersonalReference</personal_reference>
    </Notification_Data>
  </Delcampe_Notification>
```