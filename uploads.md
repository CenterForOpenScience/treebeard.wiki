| Option | Default | Explanation |
| ------------- | ------------- | ------------- |
| boolean  | `false` | Determines whether to turn dropzone on/off. If false the <a href="https://github.com/caneruguz/treebeard/wiki/using-dropzone">dropzone</a> option will be overridden.  |

###Example:
```javascript
var options ={
    ...
    uploads : false,
    ...
}
```

## Notes: 
- If you turn on pagination you will need to define resolveUrl and dropzone events so that your uploads can work. 