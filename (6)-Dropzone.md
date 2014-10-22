## Dropzone Properties

#### what is dropzone? 


Turn it on:

uploads : true


Dropzone specific properties are also available in Treebeard if the `uploads` property is set to `true`.

Example:
```javascript
var options = {
    ...
    uploads : true,
    dropzone : {            // All dropzone options.
        url: "http://www.torrentplease.com/dropzone.php",  // Users provide single URL, if they need to generate url dynamicaly they can use the events.
        drop: function(item, event){     // An example dropzone event to override.
                // this = dropzone object
                // item = item in the tree
                // event = event
            }
        }
```

## Additional Dropzone properties
For all of Dropzone options visit: http://www.dropzonejs.com/#toc_6