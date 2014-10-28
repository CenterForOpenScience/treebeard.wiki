| Option  | Explanation |
| ------------- | ------------- |
| function | This method gives the users an option to do checks and define their return  |

| Optional Available Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| from |Object| item that is being moved |
| to |Object| the target location |

###Example:
```javascript
var options ={
    ...
    movecheck : function (to, from) {
                    window.console.log("onmove: to", to, "from", from);
                }
    ...
}
```