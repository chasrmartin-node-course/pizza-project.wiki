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

# Step 0

1. Set-up your development environment 
   - install node.js (instructions here)[https://github.com/joyent/node/wiki/installation];
   - install bower (instructions here)[http://bower.io/#install-bower];
   - download and unzip the MEAN Application Starter Kit [found here](http://scotch.io/bar-talk/setting-up-a-mean-stack-single-page-application).
   - Either install MongoDB on your local machine (download [here](https://www.mongodb.org/downloads))or set up a MongoLab free account (which you can do [here](https://mongolab.com/).)