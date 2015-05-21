ResponseAccessKey is an object, returned by [getAccessKey()](getAccessKey) function, with 4 datafields.

|Param|Type|Description|
|---|---|---|
|status|boolean|true (if call ok) or false (if call not ok)|
|errorMsg|string|message giving you more information on the function call failure|
|accessKey|string|the access key you asked|
|acceptanceUrl|string|Url where to redirect the member on Delcampe's website, so he can accept (or not) your request to manage his Delcampe account|

* If status is true
    * accessKey will be filled with relevant information
    * acceptanceUrl will be filled with relevant information
    * errorMsg will be empty

* If status is false
    * data will be empty
    * errorMsg will be filled with relevant information