A ThorIO.Controller is an _endpoint_ that the client(s) can connect to using it's alias ( see client ). The controller object must implement the following public properties to be able to function as a thor-io controller (endpoint ) as well as a constructor function described below.  Such a function can be written like this.

    var ExampleController = (function() {
	
	    var exampleController = function (client) {
	    		this.alias = "example";// mandatory member
	    		this.client = client; // mandatory member
	    }	
	    // optional member
	    exampleController.prototype.onopen = function(timestamp) {
	    }
	
	    // optional member
	    exampleController.prototype.onclose = function(timestamp) {
	    }
	
	
	    return exampleController;

    })();
    
When you provide your controller(s) using the `ThorIO.Engine(Array<ThorIO.Controller>)` each controller provided will be extended with a set of "extension methods". These methods consist of function able to invoke methods on the client side.

When a controller is registred on the `ThorIO.Engine`, each controller will be extended with the following "extensions"  Theese methods is used to call/invoke methods on the callee, all clients or a subset of clients using an expression.

See full example below in the page


##Events

## .onopen(timestamp:Date)

If implemented, onopen will be fired when a client created a ThorIO.Channel to the controller.

Where exampleController is the controller implementation of yours;

    exampleController.prototype.onopen = function (timestamp){     
        this.invoke({ message: "onopen fired on foo", created: timestamp.toString(),
        age: this.age }, "say", this.alias);
    },

## .onclose(timestamp:Date) 

If implemented, onopen will be fired when a client created a ThorIO.Channel to the controller.

Where fooController is the controller implementation of yours;

    exampleController.prototype.onclose = function (timestamp){
        this.invoke({ message: "onclose fired on foo", created: timestamp.toString()
        , age: this.age }, "say", this.alias);
    },

##Methods
  
## .close()

Close a connection to the controller. When close is called the client will be notified ( onclose will be fired on the ThorIO.Channel for the actual controller )


### .invoke(data:Object,topic:string,controller:string) : void

Invokes/calls a method in the client for the callee.


Where the ThorIO.controller of yours is `fooController`. 

	 // send a message to the callee on 'foo'

     fooController.prototype.say = function (data, controller, topic) {

        this.invoke({ what: data.what, age: this.age }, "sayresult", "foo");

    };

When method "say" is called,the controller ("foo") will send and invoke a method on the callee client named "sayresult" and pass the object `{ what: data.what, age: this.age }`.

Our client (using the XSockets.NET JavaScript API ) would then have a method such as follows defined :

      foo.sayResult = function(data){
			console.log(data)
	  };
    
### .invokeToAll(data:Object,topic:string,controller:string) : void

The difference between `invokeTo` and `invoke` is that the controller will invoke the specified
method on all connected clients, sends and invokes to all connected to the specified controller in other words.

    // send a message to all clients connected to 'foo'

    fooController.prototype.all = function(data,controller,topic) {
        this.invokeToAll({ what: data.what, age: this.age }, "sayResult", "foo");
    };


Our client (using the XSockets.NET JavaScript API ) would then have a method such as follows defined :

      foo.sayResult = function(data){
			console.log(data)
	  };


Note: the `topic` could of course be diffrent from `sayResult`

### .invokeTo(expression:Function data:Object,topic:string,controller:string) : void

`invokeTo` is a power full method, to target specific clients connected to a contoller.  As you can create an expression (filter) based on each clients sertian state.

If the controller '`fooController`' has an property ( `Number` ) named age, this property ocourse can be modified from the client by call/invoke a method such as;

    fooController.prototype.setAge = function(message)
     {
       this.age = message.age;
     }



Where our `controller` uses the `invokeTo` extension ( method ) to  pass a filter such as `expression` below to target a client (connection) with a specific state.


       fooController.prototype.sayto = function (data, controller, topic) {

        var expression = function(pre) {
            // where pre is each client , and foo is the controller..
            return pre.foo.age >= 10;
        };

       // will just pass the message to clients fulfilling
       // the citera of having an age >= to 10 

        this.invokeTo(expression,
            { what: data.what, age: this.age }, "say", this.alias);

		}


### .publish(data:Object,topic:string,controller:string): void

Publish a message to the callee,  the message will only be send if the current client has created a subscription ( see channels )


      fooController.prototype.sendStuff = function(message) {

           this.publish({ say: "hello world!" }, "bar", this.alias);

      }

In this case the client have to cretate a subscription for "bar" , if no subscription exists, the message will not be delivered.

### .publishToAll(data:Object,topic:string,controller:string): void

Publish a message to all connected clients subscribing to the topic.

      fooController.prototype.sendStuff = function(message) {

           this.publish({ say: "hello world!" }, "bar", this.alias);

      }

In this case the client(s) have to cretate a subscription for "bar" , if no subscription exists, the message will not be delivered.


### .publishTo(expression:Function,data:Object,topic:string,controller:string): void

Publish a message to all connected clients subscribing to the topic and filtered by the expression.

      fooController.prototype.sendStuff = function(message) {

            var expression = function(pre) {
           		 // where pre is each client , and foo is the controller..
            	 return pre.foo.age >= 10;
            };

       		// will just pass the message to clients fulfilling
       		// the citera of having an age >= to 10 

        	this.publishTo(expression,
            	{ what: message.what, age: this.age 

      }

In this case the client(s) have to cretate a subscription for "bar" and match the expression/criteria otherwise no message will be sent

  
### .getConnections(controller:String): Array<ThorIO.Connection>

get all clients (connections ) on the specified controller

    var allConnections = this.getConnections("foo")

### .findBy(expression:function): Array<ThorIO.Controller>

TBD



##Example

Below is a full controller example ( using RPC )


    var FooController = (function() {
		var fooController = function(client) {
				this.alias = "foo"; // mandatory member
				this.client = client; // mandatory member
				this.age = 1;
			}
			// optional memmber
		fooController.prototype.onclose = function(timestamp) {
				this.invoke({
					message: "onclose fired on foo",
					created: timestamp.toString(),
					age: this.age
				}, "say", this.alias);
			},
			// optional member
			fooController.prototype.onopen = function(timestamp) {
				this.invoke({
					message: "onopen fired on foo",
					created: timestamp.toString(),
					age: this.age
				}, "say", this.alias);
			},
			// send a message to all clients connected to foo
			fooController.prototype.all = function(data, controller, topic) {
				this.invokeToAll({
					message: data.message,
					created: data.created,
					age: this.age
				}, "say", this.alias);
			};
		// send a message to callee  
		fooController.prototype.say = function(data, controller, topic) {
			this.invoke({
				message: data.message,
				created: data.created,
				age: this.age
			}, "say", this.alias);
		};
		// send to all clients with an .age greater or equal to 10
		fooController.prototype.sayTo = function(data, controller, topic) {
			var expression = function(pre) {
				return pre.foo.age >= 10;
			};
			this.invokeTo(expression, {
				message: data.message,
				created: data.created,
				age: this.age
			}, "say", this.alias);
		}
		return fooController;
    })();


