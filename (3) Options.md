## Basic Options
All customization of the grid is controlled by the options variable that is passed into Treebeard. The basic initiation of Treebeard consist of instantiating `rowHeight`, `paginate`, and `showPaginate` in your options.

Example:
```javascript
var options = {
        rowHeight : 35,         // Pixel height of the rows
        paginate : false,       // Whether the applet starts with pagination or not.
        showPaginate : false    // Show the buttons that allow users to switch between scroll and paginate.
    };
```
## Loading Data from a Server
The options include a `filesData` field and a URL can be passed into it to load a JSON file from a server/specific path.

Example:
```javascript
var options = {
        filesData : "/path/to/data",     // Path to an external JSON file
        rowHeight : 35,         
        paginate : false,       
        showPaginate : false    
    };
```

## Lazy Loading
You can lazily fetch folder contents from a server by specifying the `lazyLoad` field.

Example:
```javascript
var options = {
        filesData : "/path/to/data",
        rowHeight : 35,         
        paginate : false,       
        showPaginate : false,
        lazyLoad : true          // If true should not load the sub contents of unopen files.
    };
```