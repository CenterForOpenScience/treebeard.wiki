| Option | Explanation |
| ------------- | ------------- |
| function  | Fires when filter text is cleared  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| filterText |String| the value of the filtertext input box |

###Example:
```javascript
var options = {
    ...
    onfilterreset : function(filterText){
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