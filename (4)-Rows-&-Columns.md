## Basic Column Options
Treebeard manages columns in the options as a list of columns which in itself has specific fields to modify individual columns. The basic column options include `title`, `width`, `data`, and `sort`.

Example:
```javascript
var options = {
            ...,
            columns : [
                {
                    title: "Title",    // Name of the column
                    width : "75%",     // Width of the column in relation to the entire grid
                    data : "title",    // Name of the attribute from your JSON file/array which the grid will be pulling information from
                    sort : true        // Makes ascending/descending buttons appear and allow the column to be sortable
                },
                {
                    title: "Actions",
                    width : "25%",
                    data : "action",
                    sort : false
                }
            ]
        }
```

## Using Preferred Schemas
Treebeard comes with a few predefined schemas that can be activated with these fields:
* `folderIcons`: When set to `true` folder icons, file icons, and a open/close toggle button will be appended to the respective column
* `actionIcons`: When set to `true` action icons including adding a row, deleting a row, and information of a row will populate all rows of the respective column

## Custom Schemas
TODO