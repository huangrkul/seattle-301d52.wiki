# jQuery, Events, and The DOM

- jQuery streamlines a lot of the repetitive code you have to write.  One most common usage is the $() CSS-styled selector that replaces document.getElementById().
- It also comes with a myriad of useful methods that essentially compress entire code block into several lines.  Some notable ones are: looping through elements, event handling, animation, and ajax requests.
- jQuery is also versatile in cross-browser compatibility.  It has a built-in feature detection that optimizes the way it runs the methods depending on your browser.
- When elements are selected with jQuery selector, it roughly does the following:
  - Find matching node in DOM
  - Create the jQuery Object
  - Store references to the nodes in jQuery Object
- Since it takes time and memory to process the above, it is recommended to store the reference in a jQuery variable that starts with $.  example $div = $('div')  This is called caching jQuery object
- **implicit iteration** - If method applies to a jQuery object that returns multiple elements, it applies to all.
- jQuery also has the capability to chain multiple methods together on one single jQuery object.
- shortcut for jQuery ready event --> $(function() { //script});
- finally, for a good coverage of all the bells and whistles of jQuery methods: https://www.sololearn.com/User/Login/?ReturnUrl=%2fPlay%2fjQuery

# Pair Programming
- After reading the article and having done a good portion of it in class 201, I definitely see the benefits of pair programming.
- Personally, having to verbally walk someone through a series of instruction in coding taught myself a lot about the code structures and proper terminologies.
- In terms of efficiency, I honestly haven't experience it myself.  100% of the time, it slowed down the progress greatly in class 201.