## Basic Options
All customization of the grid is controlled by the options variable that is passed into Treebeard. The basic initiation of Treebeard consist of instantiating `divID`, `rowHeight`, `paginate`, and `showPaginate` in your options.

Example:
```javascript
var options = {
       // Div ID of where your grid will be placed
        divID : 'myGrid',       
        
        rowHeight : 35,         // Pixel height of the rows
        paginate : false,       // Whether the applet starts with pagination or not.
        showPaginate : false    // Show the buttons that allow users to switch between scroll and paginate.
    };
```
## Loading Data from a Server
The `filesData` property can also take external paths or URLs.

If you are inputting your data from a URL all you need to do is provide the path as a string into `filesData`.

Example:
```javascript
var options = {
        divID : 'myGrid',
        filesData : "/path/to/data",     // Path to an external JSON file
        rowHeight : 35,         
        paginate : false,       
        showPaginate : false    
    };
```

## Lazy Loading
You can lazily fetch folder contents from a server by specifying the `lazyLoad` property.

Example:
```javascript
var options = {
        divID : 'myGrid',
        filesData : "/path/to/data",
        rowHeight : 35,         
        paginate : false,       
        showPaginate : false,
        lazyLoad : true          // If true should not load the sub contents of unopen files.
    };
```