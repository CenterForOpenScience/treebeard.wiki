| Object  | Explanation |
| ------------- | ------------- |
| function  | Fires on keyup when filter text is changed |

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