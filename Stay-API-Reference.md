This section is a brief description of Stay API, Each script is treated as running in a **sandbox**.

## Tampermonkey API
> Now Stay(since Stay²) supported GM_/GM. API as below.

[**GM_log(message)**](GM_log)  
Print a message on the Stay popup view console.

[**GM_setValue(key, value)**]()  
Permanently stores a value under a key.

[**GM.setValue(key, value)**]()  
Permanently stores a value under a key. (async)

[**GM_getValue(key)**]()  
Retrieves a stored value for a key.

[**GM.getValue(key)**]()  
Retrieves a stored value for a key. (async)

[**GM_deleteValue(key)**]()  
Deletes a value was previously set.

[**GM.deleteValue(key)**]()  
Deletes a value was previously set. (async)

[**GM_listValues()**]()  
Retrieves an array of stored key value pairs.

[**GM.listValues()**]()  
Retrieves an array of stored key value pairs. (async)