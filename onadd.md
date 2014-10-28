| Option | Explanation |
| ------------- | ------------- |
| function  | A function is executed after a row is added  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this | Object | dropzone object |
| treebeard |Object| treebeard object |
| item |Object| item the file was added to |
| file |Object| file that was added |

###Example:
```javascript
var options ={
    ...
     onadd : function (treebeard, item, file) {
                if(item.depth == 1){
                    alert("You just added to the head parent! Props.");
                }
                else{
                    window.console.log("On add", this, treebeard, item, file, response);
                }
            },
    ...
}
```