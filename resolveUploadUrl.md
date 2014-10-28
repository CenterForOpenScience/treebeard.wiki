| Option  | Explanation|
| ------------- | ------------- |
| String  | Allows the user to calculate the url of each individual row  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| item |Object| item aced on return item.data.urls.upload |

### Example
```javascript
var options = {
    ...
    resolveUploadUrl : function (item) {
                window.console.log("resolveUploadUrl", this, item);
                return "/upload";
            },
    ...
}
```