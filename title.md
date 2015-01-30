Determines if there should be a title for the entire Table or not. 

| Option | Explanation |
| ------------- | ------------- |
| boolean  | false will not show any title. |
| String  | String of the title of the grid  |
| function  | A function that returns a mithril m() template |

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
The function needs to return a proper Mithril templte using m() : http://lhorie.github.io/mithril/mithril.html

```javascript
var options ={
    ...
    title : function(){return m('span', 'My Grid Title') },
    ...
}
```