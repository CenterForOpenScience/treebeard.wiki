## Event Callbacks
* `deletecheck : function()`: When user attempts to delete a row, allows for checking permissions etc.
* `ondelete : function()`: When row is deleted successfully, allows for additional functionality. In this callback, `this` = the parent of the deleted row.
* `movecheck : function(to, from)`: This method gives the users an option to do checks and define their return. In this callback, `to` = actual tree object we are moving to and `from` = actual tree object we are moving.
* `onmove : function(to, from)` : After move happens, allows for additional functionality. In this callback, `to` = actual tree object we are moving to and `from` = actual tree object we are moving.
* `addcheck : function(item, file)`: When user attempts to add a row, allows for checking permissions etc. In this callback, `item` = item to be added and `file` = info about the file being added.
* `onadd : function(item, response)`: After add happens, allows for additional functionality. In this callback, `item` = item that just received the added content and `response` = what's returned from the server.
* `onselectrow : function()`: After selecting a row, allows for additional functionality. In this callback, `this` = row.
* `ontogglefolder : function()`: After toggling the open/close button on a folder, allows for additional functionality. In this callback, `this` = toggled folder