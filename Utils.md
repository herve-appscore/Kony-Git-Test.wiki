<a name="Utils"></a>

## Utils : <code>object</code>
**Kind**: global namespace  

* [Utils](#Utils) : <code>object</code>
    * [.Date](#Utils.Date) : <code>object</code>
        * [.getTimeZoneOffset()](#Utils.Date.getTimeZoneOffset) ⇒ <code>String</code>
        * [.isValidDate(dateString)](#Utils.Date.isValidDate) ⇒ <code>bool</code>
        * [.validateFutureDate(date)](#Utils.Date.validateFutureDate) ⇒ <code>bool</code>
    * [.String](#Utils.String) : <code>object</code>
        * [.isAlphanumeric(data, max)](#Utils.String.isAlphanumeric) ⇒ <code>bool</code>
        * [.capitalizeFirstLetter(myString)](#Utils.String.capitalizeFirstLetter) ⇒ <code>String</code>
        * [.validateEmail(email)](#Utils.String.validateEmail) ⇒ <code>bool</code>
        * [.validatePhoneNumber(phone)](#Utils.String.validatePhoneNumber) ⇒ <code>bool</code>
    * [.Object](#Utils.Object) : <code>object</code>
        * [.setValues(obj, dict)](#Utils.Object.setValues) ⇒ <code>Object</code>
        * [.isEmpty(obj)](#Utils.Object.isEmpty) ⇒ <code>bool</code>
        * [.sortJsonArrayByProperty(objArray, prop, direction)](#Utils.Object.sortJsonArrayByProperty) ⇒ <code>Array</code>
    * [.Other](#Utils.Other) : <code>object</code>
        * [.generateId(text)](#Utils.Other.generateId) ⇒ <code>String</code>
        * [.generateDataForCollectionView(segmentData)](#Utils.Other.generateDataForCollectionView) ⇒ <code>Array</code>

<a name="Utils.Date"></a>

### Utils.Date : <code>object</code>
**Kind**: static namespace of <code>[Utils](#Utils)</code>  

* [.Date](#Utils.Date) : <code>object</code>
    * [.getTimeZoneOffset()](#Utils.Date.getTimeZoneOffset) ⇒ <code>String</code>
    * [.isValidDate(dateString)](#Utils.Date.isValidDate) ⇒ <code>bool</code>
    * [.validateFutureDate(date)](#Utils.Date.validateFutureDate) ⇒ <code>bool</code>

<a name="Utils.Date.getTimeZoneOffset"></a>

#### Date.getTimeZoneOffset() ⇒ <code>String</code>
getTimeZoneOffset - Returns the time zone offset in Hours

**Kind**: static method of <code>[Date](#Utils.Date)</code>  
**Returns**: <code>String</code> - the time zone offset in Hours (e.g.: +11:00 for Melbourne, Sydney)  
<a name="Utils.Date.isValidDate"></a>

#### Date.isValidDate(dateString) ⇒ <code>bool</code>
isValidDate - validate a string is a valid date

**Kind**: static method of <code>[Date](#Utils.Date)</code>  
**Returns**: <code>bool</code> - true if it is a vilid date  

| Param | Type | Description |
| --- | --- | --- |
| dateString | <code>String</code> | string of a date |

<a name="Utils.Date.validateFutureDate"></a>

#### Date.validateFutureDate(date) ⇒ <code>bool</code>
validateFutureDate - check if the date is a date in the future

**Kind**: static method of <code>[Date](#Utils.Date)</code>  
**Returns**: <code>bool</code> - true if it is a future date  

| Param | Type | Description |
| --- | --- | --- |
| date | <code>String</code> | a date |

<a name="Utils.String"></a>

### Utils.String : <code>object</code>
**Kind**: static namespace of <code>[Utils](#Utils)</code>  

* [.String](#Utils.String) : <code>object</code>
    * [.isAlphanumeric(data, max)](#Utils.String.isAlphanumeric) ⇒ <code>bool</code>
    * [.capitalizeFirstLetter(myString)](#Utils.String.capitalizeFirstLetter) ⇒ <code>String</code>
    * [.validateEmail(email)](#Utils.String.validateEmail) ⇒ <code>bool</code>
    * [.validatePhoneNumber(phone)](#Utils.String.validatePhoneNumber) ⇒ <code>bool</code>

<a name="Utils.String.isAlphanumeric"></a>

#### String.isAlphanumeric(data, max) ⇒ <code>bool</code>
isAlphanumeric - check if a string is alphanimeric

**Kind**: static method of <code>[String](#Utils.String)</code>  
**Returns**: <code>bool</code> - return true if the text is alphanumeric  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>String</code> | text to test |
| max | <code>number</code> | max length (optional) |

<a name="Utils.String.capitalizeFirstLetter"></a>

#### String.capitalizeFirstLetter(myString) ⇒ <code>String</code>
capitalizeFirstLetter - capitalize the first letter of a text

**Kind**: static method of <code>[String](#Utils.String)</code>  
**Returns**: <code>String</code> - formatted text  

| Param | Type | Description |
| --- | --- | --- |
| myString | <code>String</code> | text to capitalize |

<a name="Utils.String.validateEmail"></a>

#### String.validateEmail(email) ⇒ <code>bool</code>
validateEmail - check if the text is an email is valid

**Kind**: static method of <code>[String](#Utils.String)</code>  
**Returns**: <code>bool</code> - true if the text is a valid email  

| Param | Type | Description |
| --- | --- | --- |
| email | <code>String</code> | text to check |

<a name="Utils.String.validatePhoneNumber"></a>

#### String.validatePhoneNumber(phone) ⇒ <code>bool</code>
validatePhoneNumber - check if the text is a valid phone number

**Kind**: static method of <code>[String](#Utils.String)</code>  
**Returns**: <code>bool</code> - true if the text is a valid phone number  

| Param | Type | Description |
| --- | --- | --- |
| phone | <code>String</code> | text to check |

<a name="Utils.Object"></a>

### Utils.Object : <code>object</code>
**Kind**: static namespace of <code>[Utils](#Utils)</code>  

* [.Object](#Utils.Object) : <code>object</code>
    * [.setValues(obj, dict)](#Utils.Object.setValues) ⇒ <code>Object</code>
    * [.isEmpty(obj)](#Utils.Object.isEmpty) ⇒ <code>bool</code>
    * [.sortJsonArrayByProperty(objArray, prop, direction)](#Utils.Object.sortJsonArrayByProperty) ⇒ <code>Array</code>

<a name="Utils.Object.setValues"></a>

#### Object.setValues(obj, dict) ⇒ <code>Object</code>
setValues - take an object with default values and a dictionary with the same keys as the object. fill the object with dictionary values or keep default value if the dictionary doesn't provide a value

**Kind**: static method of <code>[Object](#Utils.Object)</code>  
**Returns**: <code>Object</code> - object with values set and default values where needed  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | default values |
| dict | <code>Object</code> | object to set |

<a name="Utils.Object.isEmpty"></a>

#### Object.isEmpty(obj) ⇒ <code>bool</code>
Checks for empty json objects

**Kind**: static method of <code>[Object](#Utils.Object)</code>  
**Returns**: <code>bool</code> - true if the object is empty  

| Param | Type | Description |
| --- | --- | --- |
| obj | <code>Object</code> | object to check |

<a name="Utils.Object.sortJsonArrayByProperty"></a>

#### Object.sortJsonArrayByProperty(objArray, prop, direction) ⇒ <code>Array</code>
sortJsonArrayByProperty - take a list of object and sort them by one of their property

**Kind**: static method of <code>[Object](#Utils.Object)</code>  
**Returns**: <code>Array</code> - sorted array  

| Param | Type | Description |
| --- | --- | --- |
| objArray | <code>Array</code> | array of object |
| prop | <code>String</code> | property of the objects to use for sorting the array |
| direction | <code>Number</code> | 0 for descending, 1 for ascending. |

<a name="Utils.Other"></a>

### Utils.Other : <code>object</code>
**Kind**: static namespace of <code>[Utils](#Utils)</code>  

* [.Other](#Utils.Other) : <code>object</code>
    * [.generateId(text)](#Utils.Other.generateId) ⇒ <code>String</code>
    * [.generateDataForCollectionView(segmentData)](#Utils.Other.generateDataForCollectionView) ⇒ <code>Array</code>

<a name="Utils.Other.generateId"></a>

#### Other.generateId(text) ⇒ <code>String</code>
generateId - append a random number to a text to generate a random id

**Kind**: static method of <code>[Other](#Utils.Other)</code>  
**Returns**: <code>String</code> - random id  

| Param | Type |
| --- | --- |
| text | <code>String</code> | 

<a name="Utils.Other.generateDataForCollectionView"></a>

#### Other.generateDataForCollectionView(segmentData) ⇒ <code>Array</code>
generateDataForCollectionView - take an array of data for a segment
transform the datas to put 2 element of the array into 1 row
array of data and the segment template must have matching key.
example : if you want your segment to have 2 label : call them in your segment template lblCat0 and lblCat1
the array of data needs to have a key call lblCat.

**Kind**: static method of <code>[Other](#Utils.Other)</code>  
**Returns**: <code>Array</code> - list of object formatted for 2 cell per line segment ([obj1+2,obj3])  

| Param | Type | Description |
| --- | --- | --- |
| segmentData | <code>Array</code> | list of object formatted for a segment ([obj1,obj2,obj3]) |

