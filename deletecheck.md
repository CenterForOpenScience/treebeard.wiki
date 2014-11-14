| Option | Explanation |
| ------------- | ------------- |
| boolean  | When user attempts to delete a row, allows for checking permissions etc. Returns a boolean. |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API)) |
| item |Object| Item to be deleted |

###Example:
```javascript
var options ={
    ...
     deletecheck : function (item) {
                if (item.children){
                    return false;
                }
                else{
                    window.console.log("deletecheck", this, item);
                    return true;
                }
            },
    ...
}
```