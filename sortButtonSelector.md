| Option | Default | Explanation |
| ------------- | ------------- | ------------- |
| Array  | `{}` | Allows you to change your sort icons  |

The format for this selector allows you to define in Mithril's m() what should be drawn as html. 
For example `"i.icon-chevron-up"` becomes `m('i.icon-chevron-up')`; which is translated into the html `<i class="icon-chevron-up"></i>`

###Example:
```javascript
var options ={
    ...
    sortButtonSelector : { 
        up : 'i.icon-chevron-up',
        down : 'i.icon-chevron-down'
    },
    ...
}
```

