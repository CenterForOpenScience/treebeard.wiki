| Option  | Explanation |
| ------------- | ------------- |
| Array | A javascript array that includes your data in the format shown below|
| String  | The URL or path to an external JSON file|

###Array Example:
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
];

var options ={
    ....
    filesData : 'files',
    ...
}
```

###String Example:
```javascript
var options ={
    ....
    filesData : 'path/to/file',
    ...
}
```

## Notes
- You can define the path in any way you like, but Treebeard does not validate URLs to allow for flexibility so make sure your URL works. 
- This is one option that you HAVE to define. The default option is for the demo. 