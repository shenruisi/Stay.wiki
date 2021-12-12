### Deletes a value was previously set. (async)
<p align="right">Availability</p>
<p align="right">Stay 2.0+</p>

## Declaration
```javascript
GM.deleteValue(key)
```
## Parameters
**key**   
A string.

## Return Value
[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

## Example
```javascript
await GM.deleteValue("name")
```