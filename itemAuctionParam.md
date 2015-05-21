ItemAuctionParam is an object with 25 datafields, containing the data needed to create an ItemAuction item
        
|Param|type|Description|Mandatory|
|---|---|---|---|
|country|integer|id of the country related to the item. See [[AuthorizedValues]] to have details on values for this field|Mandatory|
|id_category|integer|id of the category related to the item. See [[AuthorizedValues]] to have details on values for this field|Mandatory|
|title|string|title of the item. Maximum 120 characters long|Mandatory|

        subtitle : string : subtitle of the item. Maximum 120 characters long
        personal_reference : string : (mandatory) your personal reference for this item. Maximum 20 characters long
        description : string : description of the item
        price_starting : float : (mandatory) starting price of the item
        price_increment : float : minimum increment of the auction
        currency : string : (mandatory) currency set for the item. See AuthorizedValues to have details on values for this field
        date_end : string : end date of the item
        duration : integer : sale duration of the item. See AuthorizedValues to have details on values for this field
        prefered_end_day : string : prefered end day for the sale of the item. See AuthorizedValues to have details on values for this field
        prefered_end_hour : string : prefered end hour for the sale of the item
        renew : integer : number of times the sale will be renewed if the item is not sold. See AuthorizedValues to have details on values for this field
        option_boldtitle : boolean : option chosen (true) or not (false) for the item
        option_coloredborder : boolean : option chosen (true) or not (false) for the item
        option_highlight : boolean : option chosen (true) or not (false) for the item
        option_keepoptionsonrenewal : boolean : option chosen (true) or not (false) for the item
        option_lastminutebidding : boolean : option chosen (true) or not (false) for the item
        option_privatebidding : boolean : option chosen (true) or not (false) for the item
        option_subtitle : boolean : option chosen (true) or not (false) for the item
        option_topcategory : boolean : option chosen (true) or not (false) for the item
        option_toplisting : boolean : option chosen (true) or not (false) for the item
        option_topmain : boolean : option chosen (true) or not (false) for the item
        images : array of String objects : url of the images 

