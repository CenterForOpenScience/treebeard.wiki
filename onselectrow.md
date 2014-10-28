| Option | Explanation |
| ------------- | ------------- |
| function | A function is called when a row is selected  |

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
        alert("This is the definition data of this row!", row.data.definition);
    },
    ...
}
```