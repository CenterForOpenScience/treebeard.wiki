| Option | Explanation |
| ------------- | ------------- |
| function  | After row is added  |

| Optional Available Parameters  |Type| Explanation |
| ------------- | ------------- | ------------- |
| this | Object | dropzone object |
| treebeard |Object| treebeard object |
| item |Object| item the file was added to |
| file |Object| file that was added |
| response |Object| what's returned from the server |

###Example:
```javascript
var options ={
    ...
    onadd : function (treebeard, item, file, response){
        window.console.log("On add", this, treebeard, item, file, response);
    },
    ...
}
```