Trebeard gives you the option to select multiple items and it supports Shift and Ctrl/Cmd keys. Here are the main options and hooks for multiselect. 

## Options

| Option  | Default | Explanation |
| ------------- | ------------- | ------------- |
| Boolean  | false | Whether you want your users to be able to select multiple rows at a time. |
| String  | 'tb-multiselect' | A css class defined by Treebeard or a new css file that has background color for the row selected.|

###Example:
```javascript
var options ={
    multiselect : true,
    hoverClassMultiselect : 'tb-multiselect',
    ...
}
```

## Public Variables
#### tb.multiselected
An array of rows that are in multiselect. Each row is an instance of _item

## Methods 
#### tb.isMultiselected(id)

Checks if the given unique if (from item.id) is currently one of the multiselected items. 

#### clearMultiselected()
Removes all multiselect highlight and returns multiselect list to and empty Array.

#### tb.removeMultiselected(id)
Removes a single item from the list of multiselected. This also removes the background color. 

#### tb.highlightMultiselect()
Adds the background color to currently selected items. You shouldn't need to run this unless you programmatically changed the array of multiselected items. 