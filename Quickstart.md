## Installation
### Add Globally
Include JQuery, Mithril, and Treebeard

```html
<link rel="stylesheet" href="dist/treebeard.css" type="text/css" />
<script src="https://code.jquery.com/jquery-2.1.1.min.js"></script>
<script src="path/to/mithril.js"></script>
<script src="path/to/treebeard.js"></script>
```
### AMD/CommonJS
Treebeard comes with a wrapper that is suitable for AMD modules, Node.js style require or no module (just as global variable). 


### Install with Bower
Treebeard is now on bower. You can install from the command line and save as a dependency of your project:

    bower install treebeard --save

### CDN
Coming

## Creating a New Grid
To create a new grid in Treebeard, all you need to do is pass in a set of options into `Treebeard.run()` and it will populate into the specified div in your HTML. Please view our [(3) Options](https://github.com/caneruguz/treebeard/wiki/(3)-Options) page for detailed explanations of the options we have to offer.

Example:
```html
<html>
    <div id ="myGrid"></div>

    <script>
        var myGridOptions = {
                divID : 'myGrid',
                rowHeight : 35,
                showTotal : 15,
                paginate : false,
        }

    Treebeard.run(myGridOptions);

    </script>
</html>
```
## Adding Data
The options include the `filesData` property which can take either an array you made yourself.

When you are inputting your data as an array of objects, it must have the `id`, `name`, and  `kind`(either `"folder"` or `"item"`) properties.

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
        divID : "myGrid",
        filesData : files,     // Array variable to be passed in
        rowHeight : 35,         
        paginate : false,       
        showPaginate : false    
    };
```

## Dependencies

Treebeard requires jquery and jquery UI. If you aren't already using these here's where you can add them: 

* Jquery : http://jquery.com/
* Jquery UI : http://jqueryui.com/

Treebeard also relies on font-aweome icons, but these are not hard dependencies as you can replace how icons are shown. If you are already using font-awesome you don't need to do anything else. If not download and place the font files and font css to any location on your project (as long as the page that runs treebeard has the css loaded it will work)

http://fortawesome.github.io/Font-Awesome/ 