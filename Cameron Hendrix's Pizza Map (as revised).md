# Pizza Project

For this project, let's say you're the manager of a pizzeria and you need to track where pizzas are when they're out for delivery. You don't know the number of pizzas that could be out for delivery at any given time (i.e. the number of pizzas that could be out for delivery is random).

## Goal

To focus on the 'node' aspects of the project, generate the number of pizzas and the pizzas' locations (each an x, y pair) randomly on the backend, and store locations in MongoDB when they're generated. Then broadcast the updated location to the client browser and display it for each pizza. Repeat that at a set interval (say, half a second).

## Quick Start

I've stolen a template from Cameron Hendrix (from [here](https://gist.github.com/cmrnh/f97158157e6da206b8db) and [here](http://jsfiddle.net/epor44zt/)). Call `drawPizza()` to draw a pizza on the grid, and call `drawBoard()` to reset the grid.

## Stretch Goal

Instead of generating pizzas and coordinates randomly using node, create a version of the client app that reports geolocation back to the server and stores those instead -- note you'd have to have multiple devices connected to test it, though.