#How to create a server

(DRAFT)

This guid shows how to set up a server/endpoint (Engine) on node.js and express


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

    MyControllers.FooController = (function () {
	    var fooController = function (client) {
	        this.alias = "foo"; // mandatory member
	        this.client = client; // mandatory member
	        this.age = 1;
	    };

 	    // send a message to all clients  
       fooController.prototype.say = function (data, controller, topic) {
     	this.invoke({ message: data.message, created: data.created, 
                     age: this.age},
					 "message", this.alias);
       }; 
	    
        return fooController;

    })();

 
###Add the express WebSocket client request  to the Engine

After setting up an instance ot the `Engine` and the example controller shown above we need to add a few lines of code to our server.js file


     app.ws("/", function (ws, req) {    
       thorIO.addConnection(ws);  
    });

    app.listen(process.env.port || 1337);


This will ensure that each WebSocket request made ( using a client)  to the our express app is registred to the `Engine`. 


