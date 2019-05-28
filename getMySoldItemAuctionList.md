* To check if you have access to this function, call [getAuthorizedActions()](getAuthorizedActions).
* Call this function to get the list of sold auction items 
* If you want, you can pass, after your token, three more parameters. Those 3 parameters will be used, on our side, in a LIMIT x,y SQL statement. The third optional parameter is used to change the order of the returned items. 

# Call
* syntax : getMySoldItemAuctionList(string token, int start, int number, string order) 

|Param|Type|Description|
|---|---|---|
|token|string|Secret token. See [authenticateUser()](authenticateUser)|
|start|integer|(optional) The starting item you want to be returned|
|number|integer|(optional) The number of items you want to be returned|
|order|string|(optional)  'ASC' = returns the items in ascending order; 'DESC' = returns the items in descending order|

* examples :
    * getMySoldItemAuctionList(yourToken, 0, 100) : returns the first 100 items.
    * getMySoldItemAuctionList(yourToken, 100, 500) : returns 500 items, beginning at the hundredth item. 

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
    <SOAP-ENV:getMySoldItemAuctionList>
      <token xsi:type="xsd:string">2070888c0b8e4db76a41c70001e12fd0</token>
      <startingItem xsi:type="xsd:int">0</startingItem>
      <numberOfItems xsi:type="xsd:int">2</numberOfItems>
    </SOAP-ENV:getMySoldItemAuctionList>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

# Response

* [[ResponseItem]]

#### SOAP envelope
```
<SOAP-ENV:Envelope SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
  <SOAP-ENV:Body>
    <SOAP-ENV:getMySoldItemAuctionListResponse>
      <getMySoldItemAuctionListReturn xsi:type="ns1:ResponseItem">
        <data SOAP-ENC:arrayType="ns1:Item[2]" xsi:type="ns1:ArrayOfItem">
          <item xsi:type="ns1:Item">
            <id_item xsi:type="xsd:int">59801004</id_item>
            <id_country xsi:type="xsd:int">0</id_country>
            <id_category xsi:type="xsd:int">9</id_category>
            <title xsi:type="xsd:string">MyTitle</title>
            <subtitle xsi:type="xsd:string"/>
            <personal_reference xsi:type="xsd:string"/>
            <description xsi:type="xsd:string">My description</description>
            <price_starting xsi:type="xsd:float">0.01</price_starting>
            <fixed_price xsi:nil="true"/>
            <price_present xsi:type="xsd:float">0.01</price_present>
            <price_increment xsi:type="xsd:float">0</price_increment>
            <currency xsi:type="xsd:string">EUR</currency>
            <date_end xsi:type="xsd:string">2010-04-29 08:57:35</date_end>
            <duration xsi:type="xsd:int">7</duration>
            <prefered_end_day xsi:nil="true"/>
            <prefered_end_hour xsi:nil="true"/>
            <qty xsi:nil="true"/>
            <renew xsi:type="xsd:int">0</renew>
            <bids xsi:type="xsd:int">1</bids>
            <option_boldtitle xsi:type="xsd:boolean">false</option_boldtitle>
            <option_coloredborder xsi:type="xsd:boolean">false</option_coloredborder>
            <option_highlight xsi:type="xsd:boolean">false</option_highlight>
            <option_keepoptionsonrenewal xsi:type="xsd:boolean">false</option_keepoptionsonrenewal>
            <option_lastminutebidding xsi:type="xsd:boolean">false</option_lastminutebidding>
            <option_privatebidding xsi:type="xsd:boolean">false</option_privatebidding>
            <option_subtitle xsi:type="xsd:boolean">false</option_subtitle>
            <option_topcategory xsi:type="xsd:boolean">false</option_topcategory>
            <option_toplisting xsi:type="xsd:boolean">false</option_toplisting>
            <option_topmain xsi:type="xsd:boolean">false</option_topmain>
          </item>
          <item xsi:type="ns1:Item">
            ...
          </item>
        </data>
        <status xsi:type="xsd:boolean">true</status>
        <errorMsg xsi:nil="true"/>
        <personal_reference xsi:nil="true"/>
      </getMySoldItemAuctionListReturn>
    </SOAP-ENV:getMySoldItemAuctionListResponse>
  </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```

# Code example (PHP)

```
//FUNCTION CALL
$objSoapClient = new SoapClient('https://api.delcampe.net/soap.php?wsdl');
$return = $objSoapClient->authenticateUser('MyPersonalApiKey');

if ($return->status === true) {
  $return = $objSoapClient->getMySoldItemAuctionList($return->data);

  if ($return->status === true) {
    foreach ($return->data as $objItem) {     
      var_export($objItem->id_item, 1);
    }
  } else {
    var_export($return->errorMsg, 1);
  } 
}
```

# Note
Use [getItemInfo()](getItemInfo) to get data for each returned ID. 