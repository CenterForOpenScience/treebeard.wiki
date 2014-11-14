| Option | Explanation |
| ------------- | ------------- |
| function  | Fires when filter text is cleared  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API))  |
| filterText |String| the value of the filtertext input box |

###Example:
```javascript
var options = {
    ...
    onfilterreset : function(filterText){
          // this == Treebeard
           if (filterText === ""){
               alert("Filter cleared");
            }
            else {
                console.log("on filter reset: this", this, 'filterText', filterText);
            }
        },
    ...
}
```