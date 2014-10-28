| Option | Explanation |
| ------------- | ------------- |
| String  | Allows the user to allow for lazy loading  |

| Optional Available Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| item |Object| item acted on |

###Example: 
```javascript 
var options ={
    ...
    resolveLazyloadUrl : function (item) {
                window.console.log("resolveLazyloadUrl", this, item);
                return "small.json";
            },
    ...
}
```