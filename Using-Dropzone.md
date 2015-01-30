| Option | Explanation |
| ------------- | ------------- |
| Array | This array contains all drop zone options  |

| Dropzone Options  |Type| Explanation |
| ------------- | ------------- | ------------- |
| url | string | When users provide single URL for all uploads |
| dragstart |function| Allows uses to override the dragstart event |

###Example:
```javascript
var options ={
    ...
    dropzone :{
                url: "http://www.torrentplease.com/dropzone.php",
                dragstart : function (treebeard, event) {
                    // this = dropzone object
                    // treebeard = treebeard object
                    // event = event passed in
                    window.console.log("dragstart", this, treebeard, event);
                },
    ...
}
```

**For a listing of all dropzone options please visit here: http://www.dropzonejs.com/#toc_6**