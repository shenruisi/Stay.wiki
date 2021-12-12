### Retrieves an array of stored key value pairs. (async)
<p align="right">Availability</p>
<p align="right">Stay 2.0+</p>

## Declaration
```javascript
GM.listValues()
```
## Parameters
**key**   
A javascript array

## Return Value
[Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)

## Example
```javascript
let values = await GM.listValues()
```