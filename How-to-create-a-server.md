#How to create a server

(DRAFT)

This guide shows how to set up a server/endpoint (Engine) on node.js and express


##Dependencies 

Add the following dependencies to your package json file

     "dependencies": {
     "express": "^4.13.4",
     "express-ws": "^1.0.0"
    }


##Install the Engine (thorio)

Install thor-io from the git repo using

    npm install https://github.com/MagnusThor/thorio.git#master


##Create an instance of the Engine

 
    var express = require("express"); app = express();
    var ThorIO = require("thorio").ThorIO;  

    // arrControllers described below

    var thorIO = new ThorIO.Engine(arrControllers); 

    var expressWs = require("express-ws")(app);

    // do what ever you need to do...




Where `arrControllers` is an array of your `ThorIO.Controller` functions. Each controller in the represented in the array as follows

    [
		{ alias: "myAlias", 
		instance: Controller},
		....
	]


My FooController look as follows;  

    var FooController = (function () {
     var fooController = function (client) {
        this.alias = "foo";
        this.client = client;
        this.age = 1;
     };
     // send a message to all clients  
     fooController.prototype.say = function (data, controller, topic) {
         this.invoke({
             message: data.message,
             created: data.created,
             age: this.age
         },
	 		"message", this.alias);
     };
     return fooController;
    })();


You need to take a closer look into the concept of controllers , where a good start is to look this page https://github.com/MagnusThor/thorio/wiki/How-to-create-controllers.
 
###Add the express WebSocket client request  to the Engine

After setting up an instance ot the `Engine` and the example controller shown above we need to add a few lines of code to our server.js file


     app.ws("/", function (ws, req) {    
       thorIO.addConnection(ws);  
    });

    app.listen(process.env.port || 1337);


This will ensure that each WebSocket request made ( using a client)  to the our express app is registred to the `Engine`. 


###Complete example

When putting the pieced above together will end up with something that looks like this;

    var express = require("express");
    app = express();
    var ThorIO = require("thorio").ThorIO;

    var FooController = (function() {
	var fooController = function(client) {
		this.alias = "foo";
		this.client = client;
		this.age = 1;
	};
	// send a message to all clients  
	fooController.prototype.say = function(data, controller, topic) {
		this.invoke({
				message: data.message,
				created: data.created,
				age: this.age
			},
			"message", this.alias);
	};
	return fooController;
    })();

    var arrControllers = [{
	alias: "foo",
	instance: FooController
    }];

	var thorIO = new ThorIO.Engine(arrControllers);
	var expressWs = require("express-ws")(app);
	app.use('/examples', express.static('examples'));
	app.ws("/", function(ws, req) {
		thorIO.addConnection(ws);
	});
	app.listen(1337);

This server will host the Engine on port 1337 and give the clients access to one controller, FooController with an alias of "foo" 
