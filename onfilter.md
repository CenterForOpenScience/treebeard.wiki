| Object  | Explanation |
| ------------- | ------------- |
| function  | Fires a function on keyup when filter text is changed |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| treebeard object |
| filterText |String| the value of the filtertext input box |

###Example: 
```javascript 
var options ={
    ...
    onfilter : function(filterText){
        if(filterText === " "){
            alert("Please enter a valid String");
        } 
        else {
            console.log("on filter: this", this, 'filterText', filterText);
        }
    },
    ...
}
```