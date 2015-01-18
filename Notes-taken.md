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