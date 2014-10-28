| Option | Explanation |
| ------------- | ------------- |
| function | When a folder is opened/closed  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this | Object | treebeard object |
| item |Object| toggled folder item |
| event |Object| mouse click event object |

###Example:
```javascript
var options ={
    ...
    ontogglefolder : function (item, event) {
        window.console.log("ontogglefolder", this, item, event);
    },
    ...
}
```