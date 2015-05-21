ResponseSimple is an object, returned by some API functions, with 4 datafields.

|Param|Type|Description|
|---|---|---|
|status|boolean|true (if call ok) or false (if call not ok)|
|errorMsg|string|message giving you more information on the function call failure|
|data|string|message giving you the function call's information|
|personal_reference|string|giving you the personal reference of the item (if relevant) |

* If status is true
    * data will be filled with relevant information
    * errorMsg will be empty 

* If status is false
    * data will be empty
    * errorMsg will be filled with relevant information 
