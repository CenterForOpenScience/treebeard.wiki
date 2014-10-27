| Option | Explanation |
| ------------- | ------------- |
| function  | Fires when filter text is cleared  |

###Example:
```javascript
var options = {
    ...
    onfilterreset : function(filterText){
                console.log("on filter reset: this", this, 'filterText', filterText);
            },
    ...
}
```