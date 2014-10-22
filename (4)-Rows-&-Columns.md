## Basic Column Options
Treebeard manages columns in the options as a list of columns which in itself has specific properties to modify individual columns. The basic column options include `title`, `width`, `data`, and `sort` properties.

Example:
```javascript
var options = {
            ...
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

## Using Predefined Schemas
Treebeard comes with a few predefined schemas that can be activated with these properties:

#### folderIcons
`folderIcons`: When set to `true` folder icons, file icons, and a open/close toggle button will be appended to the respective column

#### actionIcons
 `actionIcons`: When set to `true` action icons including adding a row, deleting a row, and information of a row will populate all rows of the respective column

Example:
```javascript
var options = {
            ...
            columns : [
                {
                    title: "Title",
                    width : "75%",
                    data : "title",
                    sort : true,
                    folderIcons: true     // Additional folders, files, & open/toggle buttons are added to this column
                },
                {
                    title: "Actions",
                    width : "25%",
                    data : "action",
                    sort : false,
                    actionIcons: true     // Add, delete, and information action icons now populate this column
                }
            ]
        }
```
## Custom Schemas
If you want to add some personal customization to your columns you can use the `custom` property to add your own functions to affect the respective row and column. However, these functions must return a Mithril object.

Example:
```javascript
var options = {
            ...
            columns : [
                {
                    title: "Custom Column",
                    width : "100%",
                    data : "custom",
                    sort : true,
                    custom: function(col){    // col represents the current column
                                console.log("This is", this);     // this represents the current row
                                return m('span', this[col.data]+' --')     // A mithril object must be returned after everything is processed
                            }
                }
            ]
        }
```

If you want to add customized icons to your columns you can use the `resolve_icon` property. However, these functions must return a Mithril object.

Example:
```javascript
var options = {
            ...
            columns : [
                {
                    title: "Custom Column",
                    width : "100%",
                    data : "custom",
                    sort : true,
                    resolve_icon : function(item){     // Return a mithril m() object with the icon. Here the user can interject and add their own icons
                                       console.log(item);
                                           if(item.data.icon){
                                               return m("i.fa."+item.icon, " ");
                                           } else {
                                               return m("i.fa.fa-file ");
                                           }
                                   },
                }
            ]
        }
```