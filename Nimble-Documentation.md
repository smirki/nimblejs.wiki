
Nimble Documentation
====================

Nimble is a JavaScript library that provides a set of methods for rendering dynamic content on web pages.

Nimble Object
-------------

The `Nimble` object is the main object that contains all the methods.

### Nimble.render(data, template, item, options)

This method takes in four arguments:

-   `data`: an object that contains the data to be rendered
-   `template`: a string that represents the template for rendering the data
-   `item`: (optional) the DOM element to which the rendered content will be appended
-   `options`: (optional) an object that contains additional options for rendering

This method replaces all instances of `{{...}}` in the `template` string with the corresponding values from the `data` object. If the `loadTemplate` option is `true`, it loads the template from the specified URL and replaces `{{template}}` in the `renderedTemplate` string with the loaded template. If the `item` argument is provided, it sets the `innerHTML` property of the element to the `renderedTemplate`. If no `item` argument is provided, it returns the `renderedTemplate`.

### Nimble.grab(element)

This method takes in one argument:

-   `element`: a string or an object that represents the DOM element to be retrieved

This method retrieves the DOM element using its ID or an object that contains multiple IDs and returns it as a single element or an object.

### Nimble.apply(parent, elements)

This method takes in two arguments:

-   `parent`: a string or a DOM element that represents the parent element to which the new elements will be appended
-   `elements`: an object that contains the new elements to be added

This method adds new elements to the parent element, either by cloning an existing element or by creating a new element.

### Nimble.event(element)

This method takes in one argument:

-   `element`: a string or an object that represents the DOM element to which the event will be attached

This method returns the element object and attaches the `renderOnClick` method to it. The `renderOnClick` method takes in three arguments: `data`, `template`, and `target`. It renders the `template` with the `data` and appends the result to the `target` element when the element is clicked.

### Nimble.renderOnClick(data, template, element, target)

This method takes in four arguments:

-   `data`: an object that contains the data to be rendered
-   `template`: a string that represents the template for rendering the data
-   `element`: (optional) the DOM element to which the click event will be attached
-   `target`: (optional) the DOM element to which the rendered content will be appended

This method attaches a click event listener to the `element` object, which renders the `template` with the `data` and appends the result to the `target` element.

Export Method
-------------

Nimble can be used as a Node.js module or as a global object in the browser.

### Node.js

If using Node.js, use the following syntax to export the `Nimble` object:

javaCopy code

`module.exports = Nimble;`

### Browser

If using the browser, the `Nimble` object is exported as a global object.
Eventize
--------

The `eventize` method is used to attach a custom event to a DOM element.

### Nimble.eventize(element, eventName, callback)

This method takes in three arguments:

-   `element`: a string or an object that represents the DOM element to which the custom event will be attached
-   `eventName`: a string that represents the name of the custom event to be attached
-   `callback`: a function that will be called when the custom event is triggered

This method attaches a custom event listener to the `element` object, which calls the `callback` function when the custom event is triggered.

Error Handling
--------------

Nimble provides error handling for the `render` and `apply` methods.

### Render

If an error occurs while rendering the template, Nimble logs an error message to the console.

### Apply

If the target element is not found, Nimble creates a new `div` element and assigns the provided `key` as its `id`. It then appends the new `div` element to the parent element.

Usage Examples
--------------

    // Rendering a template with data
    var data = { name: 'John', age: 30 };
    var template = 'My name is {{name}} and I am {{age}} years old.';
    Nimble.render(data, template); // "My name is John and I am 30 years old."
    
    // Rendering a template with data and loading a sub-template
    var data = { name: 'John', age: 30 };
    var template = '<h1>{{name}}</h1>{{template}}';
    var options = { loadTemplate: '/templates/sub-template.html' };
    Nimble.render(data, template, document.body, options);
    
    // Grabbing a single element by ID
    var element = Nimble.grab('my-element');
    
    // Grabbing multiple elements by ID
    var elements = Nimble.grab({
        button: 'my-button',
        input: 'my-input'
    });
    
    // Applying new elements to an existing parent element
    var parent = 'my-parent';
    var newElements = {
        button: 'my-button',
        input: 'my-input'
    };
    
    Nimble.apply(parent, newElements);
    
    // Attaching a custom event to an element
    var element = Nimble.grab('my-element');
    Nimble.eventize(element, 'custom-event', function() {
        console.log('Custom event triggered!');
    });
    
    // Rendering a template with data when an element is clicked
    var data = { name: 'John', age: 30 };
    var template = '<h1>{{name}}</h1><p>{{age}}</p>';
    var element = Nimble.grab('my-element');
    var target = Nimble.grab('my-target');
    Nimble.renderOnClick(data, template, element, target);`
## Best Practices

-   Use the `render` method to generate dynamic content instead of manually updating the DOM.
-   Use the `grab` method to retrieve DOM elements.
-   Use the `apply` method to add new elements to a parent element.
-   Use the `eventize` method to attach custom events to DOM elements.
-   Use error handling to prevent unexpected errors and improve the user experience.

## Limitations

Nimble has the following limitations:

-   It only supports basic data types such as strings, numbers, and arrays.
-   It does not support nested templates.
-   It does not support two-way data binding.

## Conclusion

Nimble is a lightweight and easy-to-use JavaScript library for rendering dynamic content on web pages. It provides a set of methods for manipulating the DOM and handling events. Although it has some limitations, it is a useful tool for building simple and responsive web applications.