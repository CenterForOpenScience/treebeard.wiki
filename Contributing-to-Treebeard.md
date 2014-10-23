### Guidelines 
If you would like to add to Treebeard fork the project, make your changes and request a pull. Some points to keep in mind:
- Utilize the existing gulp file to process your distribution files
- Keep the folder structure the same
- Update your demo files and make sure you have a working version there
- Comment your code to describe what they do
- Use verbose names, don't abbreviate; i.e. `var length` instead of `var len`; `function does_something()` instead of `function dSth()` 
- ALWAYS use semi-colons
- Fully write out blocks, including if blocks.
- Don't go over 120 characters per line, except for comments 
   
Some good guidelines for writing javascript code can be found here: https://github.com/felixge/node-style-guide

### Components 

This Project relies on these technologies for its workflow so it's important to familiarize yourself before starting.

**Npm**  
https://www.npmjs.org/  
Node package management, for server side dependencies and making gulp work

**Bower**  
http://bower.io/  
front end dependencies


**Gulp**  
http://gulpjs.com/  
builds the distribution by running important tasks including concatenation, minification(we are not doing this yet, but will), compiling less files. 


**Bootstrap**  
http://getbootstrap.com/  
Forms the basic design with flat colors taken from elsewhere. If you are working with html you need to use the Bootstrap syntax. 

**Mithril**  
http://lhorie.github.io/mithril/  
JS framework used for building the application. This application won't make sense without some understanding of Mithril. 