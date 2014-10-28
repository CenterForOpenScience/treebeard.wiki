| Option | Explanation |
| ------------- | ------------- |
| function  | Fires when filter text is cleared  |

| Optional Available Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| filterText |String| the value of the filtertext input box |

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