ResponseSimpleBulk is an object, returned by some API functions, with 4 datafields.

|Param|Type|Description|
|---|---|---|
|status|boolean|true (if call ok) or false (if call not ok)|
|errorMsg|string|message giving you more information on the function call failure|
|data|array|array of [[ResponseSimple]] objects |
|personal_reference|string|giving you the personal reference of the item (if relevant) |

* If status is true
    * data will be filled with relevant information
    * errorMsg will be empty 

* If status is false
    * If data is null
        * errorMsg will be filled with relevant information : not authorized to call this method, too much items to insert,... 
    * If data is not null
        * data will be filled with [[ResponseSimple]] objects. Loop on this objects to detect the ones with a status set on false.