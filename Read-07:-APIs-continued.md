# REST
- REST stands for REpresentational State Transfer. When a RESTful API is called, the server will transfer to the client a representation of the state of the requested resource.
- In order for your APIs to be RESTful, you have to follow a set of constraints when you write them.  This allows easier implementation for other developers when they are accessing your API.
- A RESTful web application exposes information about itself in the form of information about its resources. It also enables the client to take actions on those resources, such as create new resources (i.e. create a new user) or change existing resources (i.e. edit a post).

# SuperAgent
- It is a light weight ajax API meant to streamline complicated request APIs.  Works with Node.js
- It uses simple syntax like request, .set(), .then(), .catch(), etc.
- absolute URL is allowed if CORS is implemented.
- There are some interesting methods like .retry() for automatic retry requests that accepts callback function.
- I can see this being very valuable when used in conjunction with heroku and back-end applications.
