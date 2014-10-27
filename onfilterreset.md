| Option | Explanation |
| ------------- | ------------- |
| function  | Fires when filter text is cleared  |

```javascript
            onfilterreset : function(filterText){   // Fires when filter text is cleared.
                // this = treebeard object;
                // filterText = the value of the filtertext input box.
                console.log("on filter reset: this", this, 'filterText', filterText);

            },
```