In some of the event hooks you will have access to the Treebeard controller functions through `this`. The following function for example has the controller passed as this:

```javascript
options = {
// ...
            onfilter : function(filterText){   // Fires on keyup when filter text is changed.
                // this = treebeard object;
                // filterText = the value of the filtertext input box.
                console.log("on filter: this", this, 'filterText', filterText);
            },
//...
```

this includes all the Treebeard methods and variables available to you. Details on what they do and how you can use them are below:

Methods
---

#### this.redraw()
If you make any changes to the tree folder structure you need to run this for the view to refresh. Changes include moving, adding or deleting. 

#### this.toggle_scroll()
Hide or show the option to change between scrolling and pagination


#### this.go_to_page(page)
Programmatically go to any page if pagination is allowed. 

#### this.page_down()
Go to the previous page.

#### this.page_up
Go to the next page .

#### this.toggle_paginate()
Turn pagination on or off

#### this.toggle_scroll()
Hide or show the option to change between scrolling and pagination


Variables 
---

#### currentPage 
If you are using pagination this will be the current page the user is on. 

#### self.treeData
TODO

#### self.flatData
TODO