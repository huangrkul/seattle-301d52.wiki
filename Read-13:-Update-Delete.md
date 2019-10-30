# Update/Delete
- HTTP CRUD: Create(POST), Read(GET), Update(PUT), Delete(DELETE)
- HTTP request contains two parts.  1) A header that contains global metadata about the browser's capabilities. 2) body that contain information necessary for the server to process the specific request. (Like HTML)
- The GET method will append form data into URL as name/value pairs (separated by &)
- The POST method will append form data to the body of the HTTP request.
- POST method is generally preferred when sending large amount of form data or private information since GET will display input as part of URL.
- If files are to be sent through HTTP request:
1. Set the method attribute to POST because file content can't be put inside URL parameters.
1. Set the value of enctype to multipart/form-data because the data will be split into multiple parts, one for each file plus one for the text data included in the form body (if text is also entered into the form).