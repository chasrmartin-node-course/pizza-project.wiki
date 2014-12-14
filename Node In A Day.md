This is a page for the Pizza.IO project.  Here are the steps for today's project:

### Prework

1. Set-up your development environment 
   - install node.js (instructions here)[];
   - install bower (instructions here)[];
   - download and unzip the MEAN Application Starter Kit [found here](http://scotch.io/bar-talk/setting-up-a-mean-stack-single-page-application).
   - Either install MongoDB on your local machine (download [here](https://www.mongodb.org/downloads))or set up a MongoLab free account (which you can do [here](https://mongolab.com/).)
1. Read Node in Action (Chapters 1 - 3) via Safari Books Online
   - Create a trial account (free for 10 days)
   - If you already did a trial, email me and I’ll set something up 
1. Review these tutorials:
   - [Setting up a MEAN stack single page application](http://scotch.io/bar-talk/setting-up-a-mean-stack-single-page-application) 
   - [Create a single-page to-do app with Node and Angular](http://scotch.io/tutorials/javascript/creating-a-single-page-todo-app-with-node-and-angular).

> (_Note: The MEAN stack tutorial is the starter kit tutorial, but use with caution as the tutorial is out of sync with the actual code.  In case of confusion, follow Obi-Wan's advice, and "Use the Source"._)

### Project

Build a simple pizza delivery service site.  

#### Step 0.

Follow the instructions in the downloaded README to install the starter kit and run it locally.  Make sure it runs and shows the various starter kit pages, which should look like:

(I'll put them in when I figure out how to host the images)

#### Step 1.

Revise the starter kit pages to fit a pizza-delivery service.  Set up simple static pages for a home page, a menu, an order page, and a progress page for the order, with an appropriate controller, service, and route for each one.

#### Step 2.

Set up a simple order page to let you order a pizza.  Go as wild as you like but remember this is a one-day project: a form with a short checklist is sufficient.

#### Step 3.

Integrate with MongoDB so each order is stored in a Mongo document.  Give the order an ID so you can list orders in progress.  (If you need a quick review on Mongoose, you can find one [here](http://mongoosejs.com/docs/).)

#### Step 4.

Extend the progress page to show each order that is active.

#### Step 5.

Generate events to show the progress for each active order, through a sequence of states like 'ordered', 'prep', 'cooking', 'out for delivery', and update the order to show it's current state and keep a history of the time for each previous state.  So, for exanple, you might have

* ordered: 10:08
* prep: started at 10:10
* cooking: started at 10:15
* out for delivery: 10:27
* delivered: 10:37.

Extend the progress page to show real-time progress updates for each active order.

_(Hint: Observe that this part has similarities to the "To Do" app in the pre-work.)_


#### Step 6 (Stretch)

Extend this with a map as in [this](https://github.com/chasrmartin-node-course/pizza-project/wiki/Cameron-Hendrix's-Pizza-Map-(as-revised)).

### Further Reading

# http://scotch.io/tutorials/javascript/node-and-angular-to-do-app-application-organization-and-structure
* http://scotch.io/tutorials/javascript/node-and-angular-to-do-app-controllers-and-services