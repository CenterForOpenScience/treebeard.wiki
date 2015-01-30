Treebeard supports jquery UI drag and dropping functionality. You need to use the following options and hooks to make it work. 

The default functionality allow you to drag and drop multiple items with multiselect.
https://github.com/caneruguz/treebeard/wiki/multiselect 

## Options

| Option  | Type | Default |  Explanation |
| ------------- | ------------- | ------------- |------------- |
| allowMove  | Boolean | true | Determines whether to turn on/off the drag and drop feature to move files/folders around  |
| dragOptions | Object| {} | jQuery UI draggable options without the methods | 
| dropOptions | Object| {} | jQuery UI droppable options without the methods | 
| dragEvents | Object| {} | jQuery UI drag events | 
| dropEvents | Object| {} | jQuery UI drop events | 

###Example:
```javascript
var options ={
    ...
    allowMove : true,
    dragOptions : {},
    dropOptions : {},
    dragEvents : {
        start : _myStartFunction
    },
    dropEvents : {
        drop : _myDropFunction,
        over : _myOverFunction
    },
    ...
}
```

## Calling your functions
When you use your own functions for drag and drop remember that 
- You will continue to have access to arguments "event" and "ui" as normally done in jQuery UI
- BUT the "this" context of your functions will be _treebeard, which gives you access to all Treebeard public variables and methods like ```tb.multiselected``` which gives you a list of which items are selected.