| Option  | Explanation |
| ------------- | ------------- |
| Array | A JSON array created in your Javascript|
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

> NOTE: your path has to be a full and valid url with http/https. 