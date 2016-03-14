A ThorIO.Controller is an endpoint that the client(s) can connect to using it's alias ( see client ). The controller object must implement the following public properties to be able to function as a thor-io controller (endpoint ) as well as a constructor function described below.  Such a function can be written like this.

    var ExampleController = (function() {

    	var exampleController = function (client) {
    		this.alias = "example";// mandatory member
    		this.client = client; // mandatory member
    }	
    return exampleController;
    })();
    
When you provide your controller(s) using the `ThorIO.Engine(Array<ThorIO.Controller>)` each controller provided will be extended with a set of "extension methods". These methods consist of function able to invoke methods on the client side.

