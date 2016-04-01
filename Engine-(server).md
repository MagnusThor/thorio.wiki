##Introduction

TBD


##Thor.IO.Engine


Create a new Engine that enables you to connect using the WebSocket client - https://github.com/MagnusThor/thorio/wiki/Client-(WebSocket)    


     ThorIO.Engine(Array<ThorIO.Controller>) : ThorIO.Engine;

**Example**

    var thorIO = new ThorIO.Engine([{alias:"foo",instance: FooController}]);

Provide an array of objects (controller) where the `instance` is the ThorIO.Controller (see below) of yours, the _alias_ is the common name for the controller.

    [{alias: string ,instance: ThorIO.Controller}]


## engine.addConnection(WebSocket)

using `express-ws` where the engine instance is name `thorIO` 

    app.ws("/", function (ws, req) {
    	thorIO.addConnection(ws); // add the connection to the engine
    });

###server.js (using express & express-ws )

Set up a thorio engine endpoint for websocket connections using express on port 1337.  The example also shows how to create a ThorIO.Controller (see `FooController` in the code example)


    var express = require("express"); app = express();
    var ThorIO = require("./thor-io.js").ThorIO;

      var FooController = (function () {
      	var fooController = function(client) {
        	this.alias = "foo"; // mandatory member
       		this.client = client; // mandatory member
    	}
    
	    // send a message to all clients connected to foo
	    fooController.prototype.all = function(data,controller,topic) {
	        this.invokeToAll({ what: data.what, age: this.age }, "all", this.alias);
	    };
	    // send a message to callee  
	    fooController.prototype.say = function (data, controller, topic) {
	        this.invoke({ what: data.what, age: this.age }, "say", this.alias);
	    };
    
	    // send to all clients with an .age greater or equal to 10
	    fooController.prototype.sayto = function (data, controller, topic) {
	        var expression = function(pre) {
	            return pre.foo.age >= 10;
	        };
	        this.invokeTo(expression,
	            { what: data.what, age: this.age }, "say", this.alias);
	    }

  	    return fooController;

    })();


    var thorIO = new ThorIO.Engine([{alias:"foo",instance: FooController}]);
    var expressWs = require("express-ws")(app);


	app.ws("/", function (ws, req) {
    	thorIO.addConnection(ws); // add the Connection
	});

    app.listen(process.env.port || 1337);

## Non WebSocket clients

If you need to connect a device that doesn't support the WebSockets protocol, you must add additional endpoints using the TCPServer described here https://github.com/MagnusThor/thorio/wiki/Engine.TCPServer-(Server)