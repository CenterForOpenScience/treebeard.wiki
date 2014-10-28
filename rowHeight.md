| Option | Explanation |
| ------------- | ------------- |
| int  | Pixel height of the rows, needed to calculate scrolls and heights  |

###Example:
```javascript
var options ={
    ...
    rowHeight : 35,
    ...
}
```

You can also define the row height with the row css by declaring .tb-row with height. (The options number takes precedence, if an option is set this will be used regardless of the css).

```css 
.tb-row {
   height : 35px; 
}
```
