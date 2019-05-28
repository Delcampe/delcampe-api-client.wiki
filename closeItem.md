* To check if you have access to this function, call [getAuthorizedActions()](getAuthorizedActions).
* Call this function to close an item on Delcampe website.
* You cannot close an auction item when there's a bid on it.
* You have to specify the reason of the closing by selecting one of the valid reason
* This function call will be placed in a queue and processed later. 

# Call
* syntax : closeItem(string token, integer idItem, string reason) 

|Param|Type|Description|
|---|---|---|
|token|string|Secret token. See [authenticateUser()](authenticateUser)|
|idItem|integer|Id of the item you want to close|
|reason|string|Reason why you want to close the item. Call  [getAuthorizedCloseItemReasons()](getAuthorizedCloseItemReasons) to get a list of valid reasons |

#### SOAP envelope
```
<SOAP-ENV:Envelope 
    xmlns:SOAP-ENV='http://schemas.xmlsoap.org/soap/envelope/'
    xmlns:xsd='http://www.w3.org/2001/XMLSchema'
    xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance' 
    xmlns:ns1='http://xml.apache.org/xml-soap' 
    xmlns:SOAP-ENC='http://schemas.xmlsoap.org/soap/encoding/' 
    SOAP-ENV:encodingStyle='http://schemas.xmlsoap.org/soap/encoding/'>
  <SOAP-ENV:Body>
    <SOAP-ENV:closeItem>
      <token xsi:type="xsd:string">e6c95bd2eb4cc458710106ecae9cde90</token>
      <id_item xsi:type="xsd:int">99664633</id_item>
      <reason xsi:type="xsd:string">TestItem</reason>
    </SOAP-ENV:closeItem>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

# Response

* [[ResponseSimple]]

#### SOAP envelope
```
<SOAP-ENV:Envelope SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
  <SOAP-ENV:Body>
    <SOAP-ENV:closeItemResponse>
      <closeItemReturn xsi:type="ns1:ResponseSimple">
        <status xsi:type="xsd:boolean">true</status>
        <errorMsg xsi:nil="true"/>
        <data xsi:type="xsd:string">Your request was taken into account!</data>
        <personal_reference xsi:nil="true"/>
      </closeItemReturn>
    </SOAP-ENV:closeItemResponse>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

# Notification
* [[Seller_Item_Close_Manually]]

# Code example (PHP)

```
//FUNCTION CALL
$objSoapClient = new SoapClient('https://api.delcampe.net/soap.php?wsdl');
$return = $objSoapClient->authenticateUser('MyPersonalApiKey');

if ($return->status === true) {
  $return = $objSoapClient->closeItem($return->data, 96485615, 'TestItem');

  if ($return->status === true) {
    var_export($return->data, 1);
  } else {
    var_export($return->errorMsg, 1);
  } 
}
```