| Object  | Explanation |
| ------------- | ------------- |
| function  | Fires on keyup when filter text is changed |

| Optional Available Parameters  | Explanation |
| ------------- | ------------- |
| this | treebeard object |
| filterText | the value of the filtertext input box |

###Example: 
```javascript 
var options ={
    ...
    onfilter : function(filterText){
        console.log("on filter: this", this, 'filterText', filterText);
    },
    ...
}
```