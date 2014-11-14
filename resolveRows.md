| Option | Default | Explanation |
| ------------- | ------------- | ------------- |
| Function  | returns a title row | Defines how rows of data will be displayed.  |

| Table Options |Type| Explanation |
| ------------- | ------------- | ------------- |
| **data** | String | The property from your data object that the information for this column is populated with 
| **filter** | Boolean | Whether this column should be included while filtering |
| **folderIcons** | Boolean | Pre-set folder icons that can be used for your implementation of the grid |
| **custom** | function | Custom functions that can be applied to this column, a Mithril object must be returned |

###Example:
```javascript
var options ={
    ...
  resolveRows : function (item) {
                return [            // Defines columns based on data
                    {
                        data : "title",  // Data field name
                        folderIcons : true,
                        filter : true
                    },
                    {
                        data : "person",
                        filter : true
                    },
                    {
                        data : "age",
                        filter : false
                    },
                    {
                        data : "action",
                        sortInclude : false,
                        custom : function (row, col) {
                            var that = this;
                            return m("button.btn.btn-danger.btn-xs", {
                                onclick: function _deleteClick(e) {
                                    e.stopPropagation();
                                    that.deleteNode(row.parentID, row.id);
                                }
                            }, " X ");
                        }
                    }
                ];
            },
    ...
}
```