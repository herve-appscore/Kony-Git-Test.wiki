Welcome to the Kony-Git-Test wiki!
## Objects

<dl>
<dt><a href="#appscore">appscore</a> : <code>object</code></dt>
<dd><p>application manager</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#invokeHTTPService">invokeHTTPService(method, URL, data, callback, info, backgroundMode)</a></dt>
<dd><p>invokeHTTPService - Invoke Http service service without passing by kony server</p>
</dd>
<dt><a href="#invokeAppService">invokeAppService(serviceId, data, callback)</a></dt>
<dd><p>invokeAppService - invoke kony service</p>
</dd>
<dt><a href="#isEmpty">isEmpty()</a> ⇒</dt>
<dd><p>Checks for empty json objects</p>
</dd>
</dl>

<a name="appscore"></a>

## appscore : <code>object</code>
application manager

**Kind**: global namespace  

* [appscore](#appscore) : <code>object</code>
    * [.loadingScreen](#appscore.loadingScreen)
        * [.show(title, msg)](#appscore.loadingScreen.show)
        * [.dismiss()](#appscore.loadingScreen.dismiss)
    * [.app](#appscore.app) : <code>object</code>
        * [.isDebugMode()](#appscore.app.isDebugMode) ⇒ <code>bool</code>
        * [.getString(key)](#appscore.app.getString) ⇒ <code>String</code>
        * [.isNetworkAvailable(type)](#appscore.app.isNetworkAvailable) ⇒ <code>bool</code>
        * [.getDeviceID()](#appscore.app.getDeviceID) ⇒ <code>String</code>
    * [.print](#appscore.print) : <code>object</code>
        * [.start()](#appscore.print.start)
        * [.stop()](#appscore.print.stop)
        * [.log(msg)](#appscore.print.log)
        * [.error(msg)](#appscore.print.error)

<a name="appscore.loadingScreen"></a>

### appscore.loadingScreen
manage the loading indicator

**Kind**: static property of <code>[appscore](#appscore)</code>  

* [.loadingScreen](#appscore.loadingScreen)
    * [.show(title, msg)](#appscore.loadingScreen.show)
    * [.dismiss()](#appscore.loadingScreen.dismiss)

<a name="appscore.loadingScreen.show"></a>

#### loadingScreen.show(title, msg)
show - show the loading screen

**Kind**: static method of <code>[loadingScreen](#appscore.loadingScreen)</code>  

| Param | Type |
| --- | --- |
| title | <code>String</code> | 
| msg | <code>type</code> | 

<a name="appscore.loadingScreen.dismiss"></a>

#### loadingScreen.dismiss()
dismiss - dismiss loading screen

**Kind**: static method of <code>[loadingScreen](#appscore.loadingScreen)</code>  
<a name="appscore.app"></a>

### appscore.app : <code>object</code>
Methods related to the application

**Kind**: static namespace of <code>[appscore](#appscore)</code>  

* [.app](#appscore.app) : <code>object</code>
    * [.isDebugMode()](#appscore.app.isDebugMode) ⇒ <code>bool</code>
    * [.getString(key)](#appscore.app.getString) ⇒ <code>String</code>
    * [.isNetworkAvailable(type)](#appscore.app.isNetworkAvailable) ⇒ <code>bool</code>
    * [.getDeviceID()](#appscore.app.getDeviceID) ⇒ <code>String</code>

<a name="appscore.app.isDebugMode"></a>

#### app.isDebugMode() ⇒ <code>bool</code>
isDebugMode - check if we are in debug mode or not

**Kind**: static method of <code>[app](#appscore.app)</code>  
**Returns**: <code>bool</code> - true if we are in debug mode  
<a name="appscore.app.getString"></a>

#### app.getString(key) ⇒ <code>String</code>
getString - return a key associated to a key

**Kind**: static method of <code>[app](#appscore.app)</code>  
**Returns**: <code>String</code> - value associated to the key. return the key if internationalisation is not used.  

| Param | Type | Description |
| --- | --- | --- |
| key | <code>String</code> | key |

<a name="appscore.app.isNetworkAvailable"></a>

#### app.isNetworkAvailable(type) ⇒ <code>bool</code>
isNetworkAvailable - check if the network is available. if no parameter is passed, it checked if any network is availlable

**Kind**: static method of <code>[app](#appscore.app)</code>  
**Returns**: <code>bool</code> - description  

| Param | Description |
| --- | --- |
| type | take : null,<br>constants.NETWORK_TYPE_ANY,<br>constants.NETWORK_TYPE_ANY,<br>constants.NETWORK_TYPE_WIFI,<br>constants.NETWORK_TYPE_3G |

<a name="appscore.app.getDeviceID"></a>

#### app.getDeviceID() ⇒ <code>String</code>
getDeviceID - return the device unique identifier

**Kind**: static method of <code>[app](#appscore.app)</code>  
**Returns**: <code>String</code> - unique id  
<a name="appscore.print"></a>

### appscore.print : <code>object</code>
methods to messages

**Kind**: static namespace of <code>[appscore](#appscore)</code>  

* [.print](#appscore.print) : <code>object</code>
    * [.start()](#appscore.print.start)
    * [.stop()](#appscore.print.stop)
    * [.log(msg)](#appscore.print.log)
    * [.error(msg)](#appscore.print.error)

<a name="appscore.print.start"></a>

#### print.start()
start - method to use in the begining of a method. Print the name of the method called

**Kind**: static method of <code>[print](#appscore.print)</code>  
<a name="appscore.print.stop"></a>

#### print.stop()
stop - method to use in the end of a method. Print the name of the method called

**Kind**: static method of <code>[print](#appscore.print)</code>  
<a name="appscore.print.log"></a>

#### print.log(msg)
log - print a custom message

**Kind**: static method of <code>[print](#appscore.print)</code>  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>String</code> | message to print |

<a name="appscore.print.error"></a>

#### print.error(msg)
error - print an error message

**Kind**: static method of <code>[print](#appscore.print)</code>  

| Param | Type | Description |
| --- | --- | --- |
| msg | <code>type</code> | description |

<a name="invokeHTTPService"></a>

## invokeHTTPService(method, URL, data, callback, info, backgroundMode)
invokeHTTPService - Invoke Http service service without passing by kony server

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| method | <code>String</code> |  |
| URL | <code>String</code> | url of the service |
| data | <code>Object</code> | data to send |
| callback |  | method to call once service call is finish |
| info | <code>type</code> | data to pass to the callback |
| backgroundMode | <code>bool</code> | add this param if you don't want to show a loading screen |

<a name="invokeAppService"></a>

## invokeAppService(serviceId, data, callback)
invokeAppService - invoke kony service

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| serviceId | <code>String</code> | id of the service |
| data | <code>Object</code> | data to send |
| callback |  | method to call once the request is sent |

<a name="isEmpty"></a>

## isEmpty() ⇒
Checks for empty json objects

**Kind**: global function  
