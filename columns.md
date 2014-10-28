| Option  | Explanation |
| ------------- | ------------- |
| Array  | Defines columns based on data  |

| Table Options |Type| Explanation |
| ------------- | ------------- | ------------- |
| **title** | String | Title of the column |
| **width** | int | Percentage width of the column relative of the grid itself|
| **data** | String | The attribute from your Array/JSON file that the information for this column is populated with 
| **filter** | Boolean | Whether this column should be included while filtering |
| **sort** | Boolean | Determines whether sorting is shown for this column |
| **sortType** | String | Determines what this column is sort by |
| **folderIcons** | Boolean | Pre-set folder icons that can be used for your implementation of the grid |
| **custom** | function | Custom functions that can be applied to this column, a Mithril object must be returned |

###Example:
```javascript
var options ={
    ...
    columns : [
        {
            title: "Title",
            width : "50%",
            data : "title",
            sort : true,
            sortType : "text",
            filter : true,
            folderIcons : true
        },
        {
            title: "Age",
            width : "10%",
            data : "age",
            sort : true,
            sortType : "number"
        },
        {
            title: "Actions",
            width : "15%",
            data : "action",
            sort : false,
            custom : function (row, col){
                var that = this;
                    return m("button.btn.btn-danger.btn-xs", {
                            onclick: function _deleteClick(e) {
                            e.stopPropagation();
                            that.deleteNode(row.parentID, row.id);
                        }
                    }, " X "
            }
        }
    ],
    ...
}
```