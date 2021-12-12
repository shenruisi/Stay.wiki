### Permanently stores a value under a key. (async)
<p align="right">Availability</p>
<p align="right">Stay 2.0+</p>

## Declaration
```javascript
GM.setValue(key, value)
```
## Parameters
**key**   
A string.

**key**   
A javascript object.

## Return Value
[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

## Example
```javascript
GM.setValue("name","stay")

await GM.setValue("name","stay")
```