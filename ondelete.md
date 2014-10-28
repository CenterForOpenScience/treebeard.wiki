| Option  | Explanation |
| ------------- | ------------- |
| function | When row is deleted successfully  |

| Optional Available Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| item |Object| a shallow copy of the item deleted, not a reference to the actual item |

###Example:
```javascript
var options ={
    ...
    ondelete : function("ondelete", this){},
    ...
}
```