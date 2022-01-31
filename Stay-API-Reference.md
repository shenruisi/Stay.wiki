This section is a brief description of Stay API, Each script is treated as running in a **sandbox**.

## Tampermonkey API
> Now Stay(since Stay²) supported GM_/GM. API as below.

[**GM_log(message)**](GM_log)  
Print a message on the Stay popup view console.

[**GM_setValue(key, value)**](GM_setValue)  
Permanently stores a value under a key.

[**GM.setValue(key, value)**](GM.setVAlue)  
Permanently stores a value under a key. (async)

[**GM_getValue(key)**](GM_getValue)  
Retrieves a stored value for a key.

[**GM.getValue(key)**](GM.getValue)  
Retrieves a stored value for a key. (async)

[**GM_deleteValue(key)**](GM_deleteValue)  
Deletes a value was previously set.

[**GM.deleteValue(key)**](GM.deleteValue)  
Deletes a value was previously set. (async)

[**GM_listValues()**](GM_listValues)  
Retrieves an array of stored key value pairs.

[**GM.listValues()**](GM.listValues)  
Retrieves an array of stored key and value pairs. (async)

[**GM.registerMenuCommand(caption, commandFunc, accessKey)**](GM.registerMenuCommand)     
This method allows user scripts to add an item to the Stay settings menu.

[**GM_registerMenuCommand(caption, commandFunc, accessKey)**](GM_registerMenuCommand)   
This method allows user scripts to add an item to the Stay settings menu.

[**GM_addStyle(css)**](GM_addStyle)   
This method adds a string of CSS to the document.
