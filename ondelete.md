| Option  | Explanation |
| ------------- | ------------- |
| function | A function is called when a row is deleted successfully  |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API)) |
| item |Object| a shallow copy of the item deleted, not a reference to the actual item |

###Example:
```javascript
var options ={
    ...
    ondelete : function(item){
        if (item.kind == "folder" && item.children){
            alert("Oh no! You deleted a parent and all its children! How could you!?");
        }
    },
    ...
}
```