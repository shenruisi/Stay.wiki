### This method allows user scripts to add an item to the Stay settings menu.
<p align="right">Availability</p>
<p align="right">Stay 2.0.2+</p>

## Declaration
```javascript
GM_registerMenuCommand( caption, commandFunc, accessKey )
```
## Parameters
**caption**   
The caption to display on the menu item.

**commandFunc**   
The function to call when this menu item is selected by the user.

**accessKey**   
A single character that can be used to select command when the menu is open. (Ignored on Stay)

## Return Value
void

## Example
```javascript
GM_registerMenuCommand("Hello, world (simple)", () => alert("Hello, world!"));
```