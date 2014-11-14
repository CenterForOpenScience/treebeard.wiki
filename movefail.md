| Option  | Explanation |
| ------------- | ------------- |
| boolean | This method gives the users an option to do checks and define their return on failures, returns a boolean  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this | Object | Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API)) |
| from |Object| item that is being moved |
| to |Object| the target location |
###Example:
```javascript
var options ={
    ...
     movefail : function (to, from) { 
                if (isInArray(from, to.children)){
                    alert("One does not simply move into children folders.");
                    return true;
                }
            },
    ...
}
```