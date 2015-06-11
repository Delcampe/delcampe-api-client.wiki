* When is it sent ?
    * when a moderator moves one of your items from a category to another one

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-06-15T15:19:21+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Move</Notification_Type>
    <Notification_Data>
      <id_item>8594429382</id_item>
      <id_category_from>9</id_category_from>
      <id_category_to>45</id_category_to>
    </Notification_Data>
  </Delcampe_Notification>
```