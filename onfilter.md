| Object  | Explanation |
| ------------- | ------------- |
| function  | Fires on keyup when filter text is changed |

```javascript 
            onfilter : function(filterText){   // Fires on keyup when filter text is changed.
                // this = treebeard object;
                // filterText = the value of the filtertext input box.
                console.log("on filter: this", this, 'filterText', filterText);
            },
```