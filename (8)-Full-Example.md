```javascript
var options = {
        filesData : "/path/to/file",
        rowHeight : 35,         // Pixel height of the rows, needed to calculate scrolls and heights
        showTotal : 15,         // Actually this is calculated with div height, not needed. NEEDS CHECKING
        paginate : false,       // Whether the applet starts with pagination or not.
        showPaginate : false,    // Show the buttons that allow users to switch between scroll and paginate. NOT YET IMPLEMENTED
        lazyLoad : false,       // If true should not load the sub contents of unopen files. NOT YET IMPLEMENTED.
        uploads : true,         // Turns dropzone on/off.
        columns : [             // Defines columns based on data
                {
                    title: "Title",
                    width : "50%",
                    data : "title",
                    sort : true,
                    folderIcons : true,
                    custom : myCustomFunc
                    
                },
                {
                    title: "Author",
                    width : "25%",
                    data : "person",
                    sort : true
                },
                {
                    title: "Actions",
                    width : "25%",
                    data : "action",
                    sort : false,
                    actionIcons : true
                }
        ],
        deletecheck : function(){  // When user attempts to delete a row, allows for checking permissions etc. NOT YET IMPLEMENTED
            // this = Item to be deleted.
        },
        ondelete : function(){  // When row is deleted successfully
            // this = parent of deleted row
            console.log("ondelete", this);
        },
        movecheck : function(to, from){
            // This method gives the users an option to do checks and define their return

            console.log("movecheck: to", to, "from", from);
            return true;
        },
        onmove : function(to, from){  // After move happens
            // to = actual tree object we are moving to
            // from = actual tree object we are moving
            console.log("onmove: to", to, "from", from);
        },
        addcheck : function(item, file){
            // item = item to be added to
            // info about the file being added
            return true; 
        },
        onadd : function(item, response){
            // item = item that just received the added content
            // response : what's returned from the server
        },
        onselectrow : function(){
            // this = row
            console.log("onselectrow", this);
        },
        ontogglefolder : function(){
            // this = toggled folder
            console.log("ontogglefolder", this);
        },
        dropzone : {            // All dropzone options.
            url: "http://www.torrentplease.com/dropzone.php",  // Users provide single URL, if they need to generate url dynamicaly they can use the events.
            dropend : function(item, event){     // An example dropzone event to override.
                // this = dropzone object
                // item = item in the tree
                // event = event
            }
        }
    };
```