Determines if there should be a title for the entire Table or not. 

| Option | Explanation |
| ------------- | ------------- |
| boolean  | false will not show any title. |
| String  | String of the title of the grid  |
| function  | A function that returns a string of the title of the grid |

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