## Basic Options
The options you pass are conbined with the default options in Treebeard.run. Below you can see some sensible defaults. All these options can be overwritten and you can find details in the indidual option pages

```javascript
    // Starts treebard with user options;
    Treebeard.run = function _treebeardRun(options) {
        Treebeard.options = $.extend({
            placement : '',
            divID : "myGrid",
            filesData : "http://localhost:63342/mGrid/demo/small.json",
            rowHeight : undefined,         // user can override or get from .tb-row height
            showTotal : 15,         // Actually this is calculated with div height, not needed. NEEDS CHECKING
            paginate : false,       // Whether the applet starts with pagination or not.
            paginateToggle : false, // Show the buttons that allow users to switch between scroll and paginate.
            uploads : true,         // Turns dropzone on/off.
            filterStyle : { float : 'right', width : '50%'},        
            columnTitles : function() {
                return [
                    {
                        title: "Title",
                        width: "50%",
                        sortType : "text",
                        sort : true
                    },
                    {
                        title: "Author",
                        width : "25%",
                        sortType : "text"
                    },
                    {
                        title: "Age",
                        width : "10%",
                        sortType : "number"
                    },
                    {
                        title: "Actions",
                        width : "15%"
                    }
                ]},
            resolveRows : function (item) {
                return [            // Defines columns based on data
                    {
                        data : "title",  // Data field name
                        folderIcons : true,
                        filter : true
                    },
                    {
                        data : "person",
                        filter : true
                    },
                    {
                        data : "age",
                        filter : false
                    },
                    {
                        data : "action",
                        sortInclude : false,
                        custom : function (row, col) {
                            var that = this;
                            return m("button.btn.btn-danger.btn-xs", {
                                onclick: function _deleteClick(e) {
                                    e.stopPropagation();
                                    that.deleteNode(row.parentID, row.id);
                                }
                            }, " X ");
                        }
                    }
                ];
            },
            hoverClass : undefined,
            showFilter : true,     // Gives the option to filter by showing the filter box.
            title : "Grid Title",          // Title of the grid, boolean, string OR function that returns a string.
            allowMove : true,       // Turn moving on or off.
            sortButtonSelector : {}, // custom buttons for sort
            onload : function () {
                // this = treebeard object;
                console.log("onload this", this);
            },
            togglecheck : function (item) {
                // this = treebeard object;
                // item = folder to toggle
                return true;

            },
            onfilter : function (filterText) {   // Fires on keyup when filter text is changed.
                // this = treebeard object;
                // filterText = the value of the filtertext input box.
                window.console.log("on filter: this", this, 'filterText', filterText);
            },
            onfilterreset : function (filterText) {   // Fires when filter text is cleared.
                // this = treebeard object;
                // filterText = the value of the filtertext input box.
                window.console.log("on filter reset: this", this, 'filterText', filterText);
            },
            createcheck : function (item, parent) {
                // this = treebeard object;
                // item = Item to be added.  raw item, not _item object
                // parent = parent to be added to = _item object
                window.console.log("createcheck", this, item, parent);
                return true;
            },
            oncreate : function (item, parent) {  // When row is deleted successfully
                // this = treebeard object;
                // item = Item to be added.  = _item object
                // parent = parent to be added to = _item object
                window.console.log("oncreate", this, item, parent);
            },
            deletecheck : function (item) {  // When user attempts to delete a row, allows for checking permissions etc.
                // this = treebeard object;
                // item = Item to be deleted.
                window.console.log("deletecheck", this, item);
                return true;
            },
            ondelete : function () {  // When row is deleted successfully
                // this = treebeard object;
                // item = a shallow copy of the item deleted, not a reference to the actual item
                window.console.log("ondelete", this);
            },
            movecheck : function (to, from) { //This method gives the users an option to do checks and define their return
                // this = treebeard object;
                // from = item that is being moved
                // to = the target location
                window.console.log("movecheck: to", to, "from", from);
                return true;
            },
            onmove : function (to, from) {  // After move happens
                // this = treebeard object;
                // to = actual tree object we are moving to
                // from = actual tree object we are moving
                window.console.log("onmove: to", to, "from", from);
            },
            movefail : function (to, from) { //This method gives the users an option to do checks and define their return
                // this = treebeard object;
                // from = item that is being moved
                // to = the target location
                window.console.log("moovefail: to", to, "from", from);
                return true;
            },
            addcheck : function (treebeard, item, file) {
                // this = dropzone object
                // treebeard = treebeard object
                // item = item to be added to
                // file = info about the file being added
                window.console.log("Add check", this, treebeard, item, file);
                return true;
            },
            onadd : function (treebeard, item, file, response) {
                // this = dropzone object;
                // item = item the file was added to
                // file = file that was added
                // response = what's returned from the server
                window.console.log("On add", this, treebeard, item, file, response);
            },
            onselectrow : function (row, event) {
                // this = treebeard object
                // row = item selected
                // event = mouse click event object
                window.console.log("onselectrow", this, row, event);
            },
            onmouseoverrow : function (row, event) {
                // this = treebeard object
                // row = item selected
                // event = mouse click event object
                window.console.log("onmouseoverrow", this, row, event);
            },
            ontogglefolder : function (item) {
                // this = treebeard object
                // item = toggled folder item
                window.console.log("ontogglefolder", this, item);
            },
            dropzone : {                                           // All dropzone options.
                url: "http://www.torrentplease.com/dropzone.php",  // When users provide single URL for all uploads
            },
            dropzoneEvents : {},
            resolveIcon : function (item) {     // Here the user can interject and add their own icons, uses m()
                // this = treebeard object;
                // Item = item acted on
                if (item.kind === "folder") {
                    if (item.open) {

                        return m("i.fa.fa-folder-open-o", " ");
                    }
                    return m("i.fa.fa-folder-o", " ");
                }
                if (item.data.icon) {
                    return m("i.fa." + item.data.icon, " ");
                }
                return m("i.fa.fa-file ");
            },
            resolveToggle : function (item) {
                var toggleMinus = m("i.fa.fa-minus-square-o", " "),
                    togglePlus = m("i.fa.fa-plus-square-o", " ");
                if (item.kind === "folder") {
                    if (item.children.length > 0) {
                        if (item.open) {
                            return toggleMinus;
                        }
                        return togglePlus;
                    }
                }
                return "";
            },
            resolvePagination : function (totalPages, currentPage) {
                // this = treebeard object
                window.console.log("resolvePAgination: totalPages: ", totalPages, " currentPage: ", currentPage);
                return m("span", "totalPages: " + totalPages + " currentPage: " + currentPage);
            },
            resolveUploadUrl : function (item) {  // Allows the user to calculate the url of each individual row
                // this = treebeard object;
                // Item = item acted on return item.data.ursl.upload
                window.console.log("resolveUploadUrl", this, item);
                return "/upload";
            },
            resolveLazyloadUrl : function (item) {
                // this = treebeard object;
                // Item = item acted on
                window.console.log("resolveLazyloadUrl", this, item);
                return false;
            },
            lazyLoadError : function (item){
                // this = treebeard object;
                // Item = item acted on
            }

        }, options);
        return m.module(document.getElementById(Treebeard.options.divID), Treebeard);
    };
```