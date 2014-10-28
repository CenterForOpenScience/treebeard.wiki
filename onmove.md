| Option | Explanation |
| ------------- | ------------- |
| function  | A function is called after a move happens  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| from |Object| item that is being moved |
| to |Object| the target location |

###Example:
```javascript
var options ={
    ...
    onmove : function (to, from) {
                if (to.children && from.kind == "folder"){
                    alert("New folder to add to the pile");
                } 
                else{
                    window.console.log("onmove: to", to, "from", from);
                }
            },
    ...
}
```