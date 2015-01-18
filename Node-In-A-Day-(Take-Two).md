# Introduction

**Node In A Day** is a course intended to take a moderately experienced programmer or front-end designer through the learning curve to create an example application using the "MEAN stack", a full stack for web application programming using Javascript both in the browser, and in the server.  "MEAN" stands for:

* MongoDB for the database
* Express.js to provide an event-driven framework allowing the application to communicate between the browser component of the application to the server component
* Angular.js to provide a basis for a very interactive browser application, and
* Node.js to provide a high-performance server managing the application.

At the end of the day, a student should have a basic application running, using the database, providing a working front end, and running under a node.js server.

We assume the student is already reasonably familiar, in particular, with HTML, so we don't concentrate on the pretty front end.  Instead, we will concentrate on these topics:

* Installing the full MEAN stack
* Familiarizing the student with *document-oriented*, "NoSQL" databases
* Understanding the basic concepts of "RESTful" APIs to web applications
* Constructing a RESTful application

[[Notes taken]]

# Prework

1. Set-up your development environment 
   - install node.js [instructions here](https://github.com/joyent/node/wiki/installation);
   - Either install MongoDB on your local machine (download [here](https://www.mongodb.org/downloads))or set up a MongoLab free account (which you can do [here](https://mongolab.com/).)  Make sure you can [[run the mongo command line client on your mongo instance]]. 
     - [[setting up a local Mongo]]
     - [[setting up a MongoLab instance]]
     - *other free mongos?*
   - install [httpie](https://pypi.python.org/pypi/httpie)

2. Review these tutorials
   - [Setting up a MEAN stack single page application](http://scotch.io/bar-talk/setting-up-a-mean-stack-single-page-application) 
   - [Create a single-page to-do app with Node and Angular](http://scotch.io/tutorials/javascript/creating-a-single-page-todo-app-with-node-and-angular).

3. Download and unpack (or clone using `git clone`) the To-Do tutorial code.  We will be stealing liberally from this.  If you clone it, you will get the results in a directory names `node-todo`. We'll assume that this is the name of the toturial code, and we'll assume your code is in a peer directory named `project`.

```
$ ls -FaCd
node-todo/ project/
``` 

### Project

We're going to follow the To Do tutorial.

#### Step 0.

Download and install the Scotch.io To Do list tutorial.  We'll be referring to this (and stealing code) as we go.

The instructions on the web page a slightly wrong, so use these steps below:

```
$ git clone https://github.com/scotch-io/node-todo.git
```

```
$ npm install 
```

Look at the file `package.json`:
```
{
  "name"         : "node-todo",
  "version"      : "0.0.0",
  "description"  : "Simple todo application.",
  "main"         : "server.js",
  "author"       : "Scotch",
  "dependencies" : {
    "express"         : "~4.6.1",
    "mongoose"        : "~3.8.13",
    "morgan"          : "~1.1.1",
    "body-parser"     : "~1.4.3",
    "method-override" : "~2.1.1"
  }
}
```

The dependencies section shows which packages are to be installed. These are:
* [express.js](http://expressjs.com/) -- an application framework that will provide tools for building our APIs under HTTP
* [mongoose.js](http://mongoosejs.com/) -- a "object-document mapper" layer for MongoDB in Node.

This includes three packages we aren't interested in for the day. 

* morgan.js -- a logging package
* body-parser -- tools for manipulating the DOM components from the browser side inside the Node server
* method-override -- a tool that lets you interpose your own code into a request handler. 

#### Step 1: Create the "Base Setup" in a new directory.

```
$ mkdir -p project/public
```

You can pick your own name for "project".  This creates the `project` directory and one subdirectory `public`.

Copy in the `package.json` file above, and run `npm install`.

Copy the code below into the base `server.js`:
```
// server.js

    // set up ========================
    var express  = require('express');
    var app      = express();                               // create our app w/ express
    var mongoose = require('mongoose');                     // mongoose for mongodb
    var morgan = require('morgan');             // log requests to the console (express4)
    var bodyParser = require('body-parser');    // pull information from HTML POST (express4)
    var methodOverride = require('method-override'); // simulate DELETE and PUT (express4)

    // configuration =================

    mongoose.connect('mongodb://node:node@mongo.onmodulus.net:27017/uwO3mypu');     // connect to mongoDB database on modulus.io

    app.use(express.static(__dirname + '/public'));                 // set the static files location /public/img will be /img for users
    app.use(morgan('dev'));                                         // log every request to the console
    app.use(bodyParser.urlencoded({'extended':'true'}));            // parse application/x-www-form-urlencoded
    app.use(bodyParser.json());                                     // parse application/json
    app.use(bodyParser.json({ type: 'application/vnd.api+json' })); // parse application/vnd.api+json as json
    app.use(methodOverride());

    // listen (start app with node server.js) ======================================
    app.listen(8080);
    console.log("App listening on port 8080");

```

Modify the `mongoose.connect()` line to point to your Mongo instance.

#### Step Two: Create a model

Again, following the tutorial, add:

```
// define model =================
    var Todo = mongoose.model('Todo', {
        text : String
    });
```

Yeah, that's it.  No DDL.  Our database consists of a bunch of JSON records:

```
{ _id: ObjectID(horrible hex number here), text:"Do this!" }
```

and the `_id` part -- which is the "primary key" is generated automagically by Mongo.

> Note that this is just demonstration so far. Our real model will be tied in with the Angular component.

#### Step 3: Create Routes

Again, following the tutorial:

```
// routes ======================================================================

    // api ---------------------------------------------------------------------
    // get all todos
    app.get('/api/todos', function(req, res) {

        // use mongoose to get all todos in the database
        Todo.find(function(err, todos) {

            // if there is an error retrieving, send the error. nothing after res.send(err) will execute
            if (err)
                res.send(err)

            res.json(todos); // return all todos in JSON format
        });
    });

    // create todo and send back all todos after creation
    app.post('/api/todos', function(req, res) {

        // create a todo, information comes from AJAX request from Angular
        Todo.create({
            text : req.body.text,
            done : false
        }, function(err, todo) {
            if (err)
                res.send(err);

            // get and return all the todos after you create another
            Todo.find(function(err, todos) {
                if (err)
                    res.send(err)
                res.json(todos);
            });
        });

    });

    // delete a todo
    app.delete('/api/todos/:todo_id', function(req, res) {
        Todo.remove({
            _id : req.params.todo_id
        }, function(err, todo) {
            if (err)
                res.send(err);

            // get and return all the todos after you create another
            Todo.find(function(err, todos) {
                if (err)
                    res.send(err)
                res.json(todos);
            });
        });
    });

```

#### Step 4: Run the app and stop and think

You can now run the primitive application with `node server.js` or `npm start`.  

What have we done?

* we have the basic structure for the application
* we've defined out API

But what's a RESTful API?

Representational State Transfer (REST) is the natural architectural style for Web APIs. The basic idea is this:

* we create a hierarchy of *resources* which are the data that we will manage, in this case "to do items".
* we name those resources using HTTP URL paths
* we manipulate them using the HTTP verbs: GET for "read", POST for "create", PUT for "update", and DELETE for, you guessed it, "delete".

Our API now has a route to '/api/todos/' and defines two operations: "read all existing todos" and "create a new todo and return the whole list of todos again."

So now that you have the app running, let's add a simple front end.

#### Step 5: Steal the front end.

We're going to now steal the scotch.io app from the download. We will assume the code is in a directory at `../node-todo`.

* copy the `config`, `public`, and `app` directories and the `server.js` file from the tutorial code.

This gives us:

```
config
└── database.js
app
├── models
│   └── todo.js
└── routes.js
public/
├── index.html
└── js
    ├── controllers
    │   └── main.js
    ├── core.js
    └── services
        └── todos.js
```

* Modify the `database.js` file to point to your own Mongo DB.

Run with `node server.js`, open <http://localhost:8080> and add a couple of to-do's.

#### Step 6: Experiment with the API.

Now we're going to look at the app from the command line, and ignore the front end we just installed.

* Read the instructions for [HttPIE](https://pypi.python.org/pypi/httpie)

* Get the basic page:

```
$ http http://localhost:8080
```

By default, HttPIE does a GET of the address you give it, and sure enough, you should get the HTML (plus some headers) from the page we have.

Now, where are the to-do items you entered?  The HTML includes just this:
```html
<!-- LOOP OVER THE TODOS IN $scope.todos -->
				<div class="checkbox" ng-repeat="todo in todos">
					<label>
						<input type="checkbox" ng-click="deleteTodo(todo._id)"> {{ todo.text }}
					</label>
				</div>

				<p class="text-center" ng-show="loading">
					<span class="fa fa-spinner fa-spin fa-3x"></span>
				</p>
```

This is because the Angular application will load our to-do's dynamically.  The data comes from our API, and all the to-do items are at `/api/todos`.  Let's look:

```
$ http http://localhost:8080/api/todos`
```

You might get an example list this:
```
HTTP/1.1 200 OK
Connection: keep-alive
Content-Length: 118
Content-Type: application/json; charset=utf-8
Date: Sun, 18 Jan 2015 18:40:46 GMT
ETag: W/"76-127759608"
X-Powered-By: Express

[
    {
        "__v": 0,
        "_id": "54bbf95cd4268c8d0469e735",
        "text": "first"
    },
    {
        "__v": 0,
        "_id": "54bbfcded4268c8d0469e736",
        "text": "second"
    }
]
```

Now, open your Mongo command line client.  The database is `test`, the collection is `todos`, so (this example is from my setup, should be made generic):
```
MongoDB shell version: 2.6.6
connecting to: test
loaded ~/.mongorc.js
18:01:46Z chasrmartin > use test
switched to db test
18:01:01Z chasrmartin > show collections
creds
kittens
system.indexes
todos
18:01:06Z chasrmartin > db.todoes.find()
18:01:31Z chasrmartin > db.todos.find()
{
	"_id" : ObjectId("54bbf95cd4268c8d0469e735"),
	"text" : "first",
	"__v" : 0
}
{
	"_id" : ObjectId("54bbfcded4268c8d0469e736"),
	"text" : "second",
	"__v" : 0
}
```

This right here demonstrates the major advantage of using the MEAN stack and MongoDB.  The database and the representation you use in the front end are clearly and closely related.

#### Step Seven: Add Dates

At this point, we have a real application running.  Now for the fun part:  Add a "date due" field to the application in the Angular component.  Instead of worrying about migrating the database, use `db.todos.drop()` from the Mongo client to drop the collection.