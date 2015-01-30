| Option  | Default | Explanation |
| ------------- | ------------- | ------------- |
| Boolean  | false | Whether you want your users to be able to select multiple rows at a time. You will have hooks that define what they can do with multiple select. See for instance "onmultiselect". |

###Example:
```javascript
var options ={
    multiselect : true,
    ...
}
```

## Notes:
- Settings this to true but not defining any 

## Related options:
- options.onmultiselect
- options.hoverClassMultiselect
- tb.isMultiselected()
- clearMultiselected()
- tb.clearMultiselect()
- tb.highlightMultiselect()