Angular minified javascript included as a script in the body of the html file.

An app.js file created and Angular module created:  
`angular.module("todoListApp", []);`  
The second argument is an empty array for the app's dependencies (none as yet). It is necessary to include this even though it's blank (or the app won't work).

The app.js file is included as a script in the html file after the minified angular javascript script.

Links for google fonts and the css stylesheet included in the head of the html file. 

hello-world.js file created.  
`angular.module('todoListApp')`  
Second parameter is not included this time because we don't want angular to create a new module; instead we want it to look for the existing module: todoListApp.

Made a directive called helloWorld and gave it a callback function:  
```
angular.module('todoListApp')
.directive('helloWorld', function() {
  return {
    template: "This is the hello world directive"
  };
});
```  
Then provided this directive in the html as `<hello-world></hello-world>`. The camel-case of the directive's name is necessary to be lowercase hyphenated in the html because Angular chose this to adhere to conventions.

The result of this is that the template "This is... etc" is injected into the directive in the html, resulting in that text being printed in the browser viewport.

Even better is that with Angular you can include that template just by including the name of the directive as an attribute of the div:  

`<div hello-word></hello-world>`  

And that works exactly the same. Pretty neat!  

If you want, you can add a restrict option into the directive with an "E" that tells Angular to only let it be used as an element i.e. `<hello-world></hello-world>` and not as an attribute i.e. `<div hello-world></div>` (the latter would not work, but the former would), as so:

```
angular.module('todoListApp')
.directive('helloWorld', function() {
  return {
    template: "This is the hello world directive",
    restrict: "E"
  };
});
``` 



