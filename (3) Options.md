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
## Loading Data to the Grid
The options include the `filesData` property which can take either an array you made yourself or an URL.

If you are inputting your data as an array of objects, it must have the `id`, `name`, and  `kind`(either `"folder"` or `"item"`) properties.

Example:
```javascript
var files = [
    {id: 1, name: 'My Documents', kind: 'folder',
    children: [
      {id: 2, name: 'mydoc.txt', kind: 'item'},
    ]},
    {id: 3, name: 'Music', kind: 'folder',
    children: [
      {id: 4, name: 'psycho-killer.mp3', kind: 'item'}
    ]}
]

var options = {
        filesData : files,     // Array variable to be passed in
        rowHeight : 35,         
        paginate : false,       
        showPaginate : false    
    };
```

If you are inputting your data from a URL all you need to do is provide the path as a string into `filesData`.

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
You can lazily fetch folder contents from a server by specifying the `lazyLoad` property.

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