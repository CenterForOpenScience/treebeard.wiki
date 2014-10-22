## Event Callbacks
### deletecheck
* `deletecheck : function()`: When user attempts to delete a row, allows for checking permissions etc.

Example:
```javascript
deletecheck : function(){
            // this = item to be deleted.
            //returns true or false
            return true; 
        }
```
### ondelete
* `ondelete : function()`: When row is deleted successfully, allows for additional functionality.

Example:
```javascript
ondelete : function(){
            // `this` = the parent of the deleted row
            console.log("ondelete", this);
        }
```
### movecheck
* `movecheck : function(to, from)`: This method gives the users an option to do checks and define their return.

Example:
```javascript
 movecheck : function(to, from){
            // to = actual tree object we are moving to
            // from = actual tree object we are moving
            console.log("movecheck: to", to, "from", from);
            return true;
        }
```
### onmove
* `onmove : function(to, from)` : After move happens, allows for additional functionality.

Example:
```javascript
onmove : function(to, from){  // After move happens
            // to = actual tree object we are moving to
            // from = actual tree object we are moving
            console.log("onmove: to", to, "from", from);
        }
```
### addcheck
* `addcheck : function(item, file)`: When user attempts to add a row, allows for checking permissions etc.

Example:
```javascript
addcheck : function(item, file){
            // item = item to be added to
            // info about the file being added
            return true; 
        },
```
### resolve_upload_url
* `resolve_upload_url : function(item)`: Allows the user to calculate the url of each individual row just before file add.

Example:
```javascript
resolve_upload_url : function(item){
            //item = item that is being added
            return "/upload";
        }
```
### onadd
* `onadd : function(item, response)`: After add happens, allows for additional functionality.

Example:
```javascript
onadd : function(item, response){
            // item = item that just received the added content
            // response : what's returned from the server
        }
```
### onselectrow
* `onselectrow : function()`: After selecting a row, allows for additional functionality.

Example:
```javascript
onselectrow : function(){
            // this = row
            console.log("onselectrow", this);
        }
```
### ontogglefolder
* `ontogglefolder : function()`: After toggling the open/close button on a folder, allows for additional functionality.

Example:
```javascript
ontogglefolder : function(){
            // this = toggled folder
            console.log("ontogglefolder", this);
        }
```