| Option  | Explanation |
| ------------- | ------------- |
| function | This method gives the users an option to do checks during a move event. Returns a boolean.  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API)) |
| from |Object| item that is being moved |
| to |Object| the target location |

###Example:
```javascript
var options ={
    ...
    movecheck : function (to, from) {
                    if(to.kind == "folder" && from.kind == "folder"){
                        alert("Folders in folders in folders in folders...");
                    }
                }
    ...
}
```