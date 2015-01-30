Treebeard has it's own modal that works exactly like a bootstrap modal but covers only the grid table and not the entire website. Use of this modal is completely optional. 

If you would like to use a modal you can update the modal data and use it's methods to change the view: 

**Update Modal**
   
```javascript
    // tb = Treebeard object 
    var actions,
        contentMithril;
    actions = m('button', 'Add');
    contentMithril = m('div', 'Are your sure you want to add this?');
    tb.modal.update(contentMithil, actions);
```

**Show**
   
```javascript
    // tb = Treebeard object 
    tb.modal.actions = m('button', 'Add');
    tb.modal.content = m('div', 'Are your sure you want to add this?');
    tb.modal.show();
```


**Dismiss**
   
```javascript
    // tb = Treebeard object 
    tb.modal.dismiss();
```
