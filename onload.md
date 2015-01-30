| Object  | Explanation |
| ------------- | ------------- |
| function  | Fires a function when Mithril has finished drawing the grid. |

| Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this |Object| Treebeard object with its public methods ([API](https://github.com/caneruguz/treebeard/wiki/Treebeard-API)) |


###Example: 
```javascript 
var options ={
    ...
    onload : function(){
        // this == Treebeard object with access to public methods (API). 
        _poLoadOpenChildren.call(this); // You can run your own functions to change the view 
        $('.gridWrapper').on('mouseout', function(){ // Or apply jQuery listeners
            rowDiv.removeClass('po-hover');
        });
    },
    ...
}
```


## Notes
- If you are using lazyloading not all your data will be available at this point. Use "onlazyload" method instead.
- This is a good place to apply jQuery listeners if all your data is loaded. But remember that Mithril will redraw rows, destoring the DOM elements and recreating them. You need to dynamically apply listeners using something like: 
```javascript 
   $(document).on('click', '.tb-row', function() {
     // Do your thing....
   });
```