### Retrieves a stored value for a key. (async)
<p align="right">Availability</p>
<p align="right">Stay 2.0+</p>

## Declaration
```javascript
GM.getValue(key)
```
## Parameters
**key**   
A string.

## Return Value
[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

## Example
```javascript
let name = await GM.getValue("name")
```