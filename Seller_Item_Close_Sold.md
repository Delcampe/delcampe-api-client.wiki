* When is it sent ?
   * when an item is sold on the website

* The reception of this notification can be tested by calling [testNotification()](testNotification)
* The fields <url_to_item> and <url_to_rating> are URL-encoded according to RFC 1738 

### Example
```
<?xml version="1.0" encoding="UTF-8"?>
  <Delcampe_Notification>
    <Notification_Token>MyNotificationToken</Notification_Token>
    <Notification_Datetime>2010-06-15T15:19:21+02:00</Notification_Datetime>
    <Notification_Type>Seller_Item_Close_Sold</Notification_Type>
    <Notification_Data>
      <seller_nickname>test_seller</seller_nickname>
      <id_item>55943975</id_item>
      <item_title>Title of the item</item_title>
      <best_bid>12.00</best_bid>
      <best_bid_currency>Eur</best_bid_currency>
      <qty>1</qty>
      <personal_reference>MyPersonalReference</personal_reference>
      <url_to_item>http%3A%2F%2Fwww.delcampe.net%2Fitem.php%3Flanguage%3DF%26id%3D96798976</url_to_item>
      <bids_qty>1</bids_qty>
      <visits_counter>2</visits_counter>
      <buyer_id>57252065</buyer_id>
      <buyer_nickname>test_buyer</buyer_nickname>
      <buyer_email>buyer@hotmail.com</buyer_email>
      <buyer_spoken_languages>French</buyer_spoken_languages>
      <buyer_language>French</buyer_language>
      <buyer_firstname>John</buyer_firstname>
      <buyer_surname>Doo</buyer_surname>
      <buyer_address>buyer street</buyer_address>
      <buyer_zipcode>6542</buyer_zipcode>
      <buyer_city>Paris</buyer_city>
      <buyer_state></buyer_state>
      <buyer_country>FR</buyer_country>
      <buyer_phone></buyer_phone>
      <buyer_rating_nbr>20</buyer_rating_nbr>
      <buyer_rating_percentage>98</buyer_rating_percentage>
      <url_to_rating>http%3A%2F%2Fwww.delcampe.net%2Fitem.php%3Flanguage%3DF%26id%3D96798976%23rating</url_to_rating>
    </Notification_Data>
  </Delcampe_Notification>
```