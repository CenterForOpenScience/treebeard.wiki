| Option  | Explanation |
| ------------- | ------------- |
| function  | A function that is executed when a row is created successfully  |

| Optional Available Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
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