# EJS
- EJS is a templating language that lets you generate HTML markup with plain JavaScript.
- It is also a node package that need to be installed and required in your server.js
- EJS uses <%= %> for variable injection.  Very similar to {{}} in handlebar.
- file extension in the front end should be .ejs (index.ejs)
- 'path' is part of cors package that allows concatenating paths.
- It also allows for loop to be passed into the front-end using <% for() {%> and closing it with <% } %>
- If Else = <% if() { %> close with <% } else { $>  <% } %> This will also run through an array.
- express-ejs-layouts handle layouts on your front end.  It is a node package that you need to download and require.
- with layouts, use <%- body %> for the wrapper file that would appear in all ejs files.  Which works a lot like partials.

# EJS Partial
- partial, unlike layout, is native to ejs and does not require additional installation.
- partial works similar like layouts where you can include a ejs file into another ejs file.  <%- include('path') %>
- The <%-%> tags allow unescaped content onto the page.  Meaning HTML tags will be read as actual tags.
- Common use case is header, navbar, and footer.  Essentially any body of code that is going to be re-used in multiple pages.



