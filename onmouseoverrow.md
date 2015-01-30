| Option | Explanation |
| ------------- | ------------- |
| function | Runs when the mouse is hovering over a row.  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this | Object | treebeard object |
| item |Object| the row being hovered over |
| event |Object| mouseover event object |

###Example:
```javascript
var options ={
    ...
    onmouseoverrow : function (row, event) {
            // You might for instance show a menu based on hover
            hoverInfo.currentHoverID = row.id;
            hoverInfo.currentHoverElement = $(event.target).closest('.tb-row');
            hoverInfo.show();
        },
    ...
}
```

## Notes
- This method runs **many** times, be careful about performance when building your own functions here. 
