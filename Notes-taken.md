* "i was getting 'Uncaught error: no module scotchToDo' until i moved my ng-app="scotchToDo" declaration to the body tag from the html tag"

* "also, i changed my code in server.js to serve `index.html` to this
```
app.get('/api/', function (req, res) {
   console.log(res);
   res.sendFile('./public/index.html');
});
```
from using `*` because I was getting an error that "`res does not have sendFile method`"

> Need to look at the code after we're done.

* when connecting to my mongolab instance from the shell, i was getting this error 
```
"2015-01-18T14:35:44.960-0500 error: {
	"$err" : "not authorized for query on todos.system.namespaces",
	"code" : 13
} 
```
at src/mongo/shell/query.js:131" on the "show collections" command

> This went away when Morgan re-connected to the DB.