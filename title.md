| Option | Explanation |
| ------------- | ------------- |
| boolean  | Determines if there is a title or not |
| String  | String of the title of the grid  |
| function  | A function that returns a string  |

###Boolean Example:
```javascript
var options ={
    ...
    title : false,
    ...
}
```

###String Example:
```javascript
var options ={
    ...
    title : "My Grid",
    ...
}
```

###Function Example:
```javascript
var options ={
    ...
    title : function(){return "Look! Function Title"},
    ...
}
```