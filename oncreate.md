| Option  | Explanation |
| ------------- | ------------- |
| function  | A function that is executed when a row is created successfully  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API))|
| item |Object| Item to be added |
| parent |Object| Parent to be added to |

###Example:
```javascript
var options ={
    ...
     oncreate : function (item, parent) {  
                if (item.kind == "folder" && parent.kind == "folder"){
                    alert("You've place a folder into another folder");
                }
                else{
                    window.console.log("oncreate", this, item, parent);
                }
            },
    ...
}
```