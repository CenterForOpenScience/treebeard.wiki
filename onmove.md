| Option | Explanation |
| ------------- | ------------- |
| function  | A function is called after a move happens  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API)) |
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