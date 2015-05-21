 ResponseApiKey is an object, returned by [getApiKey()](getApiKey) function, with 4 datafields.

|Param|Type|Description|
|---|---|---|
|status|boolean|true (if call ok) or false (if call not ok)|
|errorMsg|string|message giving you more information on the function call failure|
|apiKey|string|the api key you asked|
|accepted|boolean|tells you if the user accepted to give you access on his account (true) or not (false).|

* If status is true
    * If accepted is true
        * apiKey will be filled with relevant information
        * errorMsg will be empty 
    * If accepted is false
        * apiKey will be empty
        * errorMsg will be empty
 
* If status is false
    * data will be empty
    * errorMsg will be filled with relevant information