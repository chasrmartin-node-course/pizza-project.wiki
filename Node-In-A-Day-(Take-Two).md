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

# Prework

1. Set-up your development environment 
   - install node.js (instructions here)[https://github.com/joyent/node/wiki/installation];
   - install bower (instructions here)[http://bower.io/#install-bower];
   - download and unzip the MEAN Application Starter Kit [found here](http://scotch.io/bar-talk/setting-up-a-mean-stack-single-page-application).
   - Either install MongoDB on your local machine (download [here](https://www.mongodb.org/downloads))or set up a MongoLab free account (which you can do [here](https://mongolab.com/).)
   - install (httpie)[https://pypi.python.org/pypi/httpie]

2. Review these tutorials
   - [Setting up a MEAN stack single page application](http://scotch.io/bar-talk/setting-up-a-mean-stack-single-page-application) 
   - [Create a single-page to-do app with Node and Angular](http://scotch.io/tutorials/javascript/creating-a-single-page-todo-app-with-node-and-angular).

### Project

We're going to follow the To Do tutorial.

#### Step 0.

Download and install the Scotch.io To Do list tutorial.  The instructions on the web page a slightly wrong, so use these steps below:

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
* (express.js)[http://expressjs.com/] -- an application framework that will provide tools for building our APIs under HTTP
* (mongoose.js)[http://mongoosejs.com/] -- a "object-document mapper" layer for MongoDB in Node.

This includes three packages we aren't interested in for the day. 

* morgan.js -- a logging package
* body-parser -- tools for manipulating the DOM components from the browser side inside the Node server
* method-override -- a tool that lets you interpose your own code into a request handler. 
