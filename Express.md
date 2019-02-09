**To start your project from scratch:**

Just run
 
**npm init or yarn init**

We instantiate an application by calling its app() method.

Once we have the application object, we tell it to listen for GET requests on the / path, using
the get() method.

There is a method for every HTTP verb: get() , post() , put() , delete() , patch() :

* `app.get('/', (req, res) => { /* */ })`
* `app.post('/', (req, res) => { /* */ })`
* `app.put('/', (req, res) => { /* */ })`
* `app.delete('/', (req, res) => { /* */ })`
* `app.patch('/', (req, res) => { /* */ })`

Express sends us two objects in this callback, which we called req and res , that represent
the Request and the Response objects.
Request is the HTTP request. It can give us all the info about that, including the request
parameters, the headers, the body of the request, and more.
Response is the HTTP response object that we'll send to the client.

**Query String**

The query string is the part that comes after the URL path and starts with a question mark ?

