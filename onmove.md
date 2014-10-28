| Option | Explanation |
| ------------- | ------------- |
| function  | After move happens  |

| Optional Available Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| from |Object| item that is being moved |
| to |Object| the target location |

###Example:
```javascript
var options ={
    ...
    onmove : function (to, from) {
                 window.console.log("onmove: to", to, "from", from);
            },
    ...
}
```