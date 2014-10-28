| Option | Explanation |
| ------------- | ------------- |
| function | When a row is selected  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this | Object | treebeard object |
| row |Object| item selected |
| event |Object| mouse click event object |

###Example:
```javascript
var options ={
    ...
    onselectrow : function (row, event) {
        window.console.log("onselectrow", this, row, event);
    },
    ...
}
```