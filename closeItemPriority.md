* To check if you have access to this function, call [getAuthorizedActions()](getAuthorizedActions).
* Call this function if you need to **close immediately** an item on Delcampe website.
* This closing method must **only** be used to close an item sold on another website. However, note that you cannot close a Delcampe auction item if there's a bid on it.
* A delay of 5 seconds is applied between two calls of this function.

# Call
* syntax : closeItemPriority(string token, integer idItem) 

|Param|Type|Description|
|---|---|---|
|token|string|Secret token. See [authenticateUser()](authenticateUser)|
|idItem|integer|Id of the item you want to close|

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
    <SOAP-ENV:closeItemPriority>
      <token xsi:type="xsd:string">30df4259225ca44280be10978efa87f2</token>
      <id_item xsi:type="xsd:int">99664631</id_item>
    </SOAP-ENV:closeItemPriority>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

# Response

* [[ResponseSimple]]

#### SOAP envelope
```
<SOAP-ENV:Envelope SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
  <SOAP-ENV:Body>
    <SOAP-ENV:closeItemPriorityResponse>
      <closeItemPriorityReturn xsi:type="ns1:ResponseSimple">
        <status xsi:type="xsd:boolean">true</status>
        <errorMsg xsi:nil="true"/>
        <data xsi:type="xsd:string">Your item #99664631 has been closed!</data>
        <personal_reference xsi:nil="true"/>
      </closeItemPriorityReturn>
    </SOAP-ENV:closeItemPriorityResponse>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

# Code example (PHP)

```
//FUNCTION CALL
$objSoapClient = new SoapClient('https://api.delcampe.net/soap.php?wsdl');
$return = $objSoapClient->authenticateUser('MyPersonalApiKey');

if ($return->status === true) {
  $return = $objSoapClient->closeItemPriority($return->data, 96485615);

  if ($return->status === true) {
    var_export($return->data, 1);
  } else {
    var_export($return->errorMsg, 1);
  } 
}
```