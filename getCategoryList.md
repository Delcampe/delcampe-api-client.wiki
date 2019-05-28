Call this function to get the list of Delcampe's categories you can set in [addItemAuction()](addItemAuction) or [addItemFixedPrice()](addItemFixedPrice).

# Call

* syntax : getCategoryList(string token, string language, integer parentCategoryID, integer showOnlyLeaves) 

|Param|Type|Description|Mandatory|
|---|---|---|---|
|token|string|Secret token. See [authenticateUser()](authenticateUser)|Mandatory|
|language|string|Contains the data needed to create an auction item. Default value : 'E'. See hereunder the available values.|Optional|
|parentCategoryID|integer|The parent category ID. If you don't specify a parent category ID, it returns all Delcampe's parent categories tree.|Optional|
|showOnlyLeaves|integer|Default value : 0. Possible values : 0 or 1. If set to 1, this function returns only the categories in wich you can post items (leaves-categories, without child category under it). If set to 0, it returns all the parent categories.|Optional|

* Language : 
    * 'E' : english
    * 'F' : français
    * 'I' : italiano
    * 'S' : español
    * 'G' : german
    * 'N' : nederlands 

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
        <SOAP-ENV:getCategoryList>
            <token xsi:type="xsd:string">677558862ece442dfbe81b295441f72b</token>
            <lang xsi:type="xsd:string">E</lang>
            <idParent xsi:type="xsd:int">0</idParent>
        </SOAP-ENV:getCategoryList>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```
# Response

* [[ResponseCategory]], giving you a list of Delcampe's categories (regarding parent ID set) 

#### SOAP envelope
```
<SOAP-ENV:Envelope SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/">
    <SOAP-ENV:Body>
        <SOAP-ENV:getCategoryListResponse>
            <getCategoryListReturn xsi:type="ns1:ResponseCategory">
                <data SOAP-ENC:arrayType="ns1:Category[8]" xsi:type="ns1:ArrayOfCategory">
                    <item xsi:type="ns1:Category">
                        <id xsi:type="xsd:int">-8</id>
                        <id_site xsi:type="xsd:int">8</id_site>
                        <name xsi:type="xsd:string"> Old Paper</name>
                        <id_parent xsi:type="xsd:int">0</id_parent>
                        <child xsi:type="xsd:boolean">true</child>
                        <selectable xsi:type="xsd:boolean">true</selectable>
                    </item>
                    <item xsi:type="ns1:Category">
                        ...
                    </item>
                </data>
                <status xsi:type="xsd:boolean">true</status>
                <errorMsg xsi:nil="true"/>
                <personal_reference xsi:nil="true"/>
            </getCategoryListReturn>
        </SOAP-ENV:getCategoryListResponse>
    </SOAP-ENV:Body>
</SOAP-ENV:Envelope>
```
# Code example (PHP)
```
//FUNCTION CALL
$objSoapClient = new SoapClient('https://api.delcampe.net/soap.php?wsdl');
$return = $objSoapClient->authenticateUser('MyPersonalApiKey');

if ($return->status === true) {
    $return = $objSoapClient->getCategoryList($return->data, 'E', 0);

    if ($return->status === true) {
        foreach ($return->data as $objCategory) {     
            var_export($objCategory->name, 1);
        }
    } else {
        var_export($return->errorMsg, 1);
    } 
}
```
# Notes

You can use the following links to get ready-to-use printable lists:

* [ALL Categories](http://www.delcampe.net/categories_print.php?language=E&site=0)
* [Stamps Categories](http://www.delcampe.net/categories_print.php?language=E&site=1)
* [Postcards Categories](http://www.delcampe.net/categories_print.php?language=E&site=2)
* [Coins Categories](http://www.delcampe.net/categories_print.php?language=E&site=3)
* [Books Categories](http://www.delcampe.net/categories_print.php?language=E&site=4)
* [Other Collections Categories](http://www.delcampe.net/categories_print.php?language=E&site=5)
* [Phonecards Categories](http://www.delcampe.net/categories_print.php?language=E&site=6)
* [Pins Categories](http://www.delcampe.net/categories_print.php?language=E&site=7)
* [Old Paper Categories](http://www.delcampe.net/categories_print.php?language=E&site=8)