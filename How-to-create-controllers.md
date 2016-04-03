#Guide - Controllers and more.

This page contains samples of the main concept of thor.io. Hopefully they will bring some light to the subject.


##Start by creating a controller (base).


The controller is a server side module that your clients create a channel to. A channel can be considered to be an instance of the controller.

Let's create a namespace for our controllers.

    var MyControllers = {};


A controller must implement the following members: 


    MyControllers.FirstController = (function () {
    
	     var firstController = function (client) {

	        this.alias = "first"; // mandatory member
	        this.client = client; // mandatory member
	      
	     };

		// optional member
		firstController.prototype.onopen = function(){
	
		};

		// optional member
		firstController.prototype.onclose = function(){
		
		};

		return firstController;

    })();

## Adding methods to the controller.

If we extend the code above with a function called `sendMessage` we will have a method that our clients can invoke.

   
		
		firstController.prototype.sendMessage = function(message){

		});
			
The client would then do the following:

    
     firstController.invoke("sendMessage",{name:"John Doe", age:45,gender:male}"); 


## How to broadcast a message to all clients.

Let's say that our `sendMessage` method above, the method that we added above to our controller, needs to send the message forward to "all clients" connected to the engine as well as our "firstController", then we use the `.invokeToAll` method.
 
     firstController.prototype.sendMessage = function(message){

			this.invokeToAll(messsage,"gotMessage",
			this.alias); // <--- look here

	 });

When a messages hits the `sendMessage` method, we just forward it onto a new topic `gotMessage`

So, our client then needs a listener for `gotMessage` 


      firstController.on("gotMessage", function(message) {
				// got a message (object) that says  
               // {name:"John Doe", age:45,gender:male}  
	  });      

## How to send back a message to the callee.

Let us continue to use the `sendMessage` method we created , and say that we want to pass a message back to the callee, then the callee is the client invoking the method.

      firstController.prototype.sendMessage = function(message){

			this.invokeToAll(messsage,"gotMessage",this.alias);

			this.invoke({message:"Send to all completed"},
			"receipt",this.alias) ; // <--- look here

	 });
  
As you can see, we added another statement `.invoke`. This method sends *only* to the callee.  In this case a message saying "send to completed" using a `topic` of "receipt", enables the client to then "listen".

      firstController.on("receipt", function(message) {
			// do stuff with the receipt				
	  }); 


##How to target one or more users.

The most efficient way to filter & target clients is to use the concept of state. State is based on properties on the controller that the Engine evaluates when sending messages.   By using the `invokeTo` method and 1-n properties you can filter who to send the particular message to. Let's say that our controller has a property named `age`. Let's go back to our controller first.

We add a property `age` to our constructor function as follows:

        var firstController = function (client) {

	        this.alias = "first"; // mandatory member
	        this.client = client; // mandatory member

			this.age = 1; // <--- the property of yours...
	      
	     };


Let's add another method to our controller named `sendMessageTo`. We will need an expression that filters out our "targets". Let's say that we just want to target clients that have an age greater than 10 `age > 10`

    firstController.prototype.sendMessageTo = function(message){
	
			var expression = function(pre) {
				
					return pre["first"].age > 10;
	
			});

		this.invokeTo(expression,message,"gotMessage") <-- look here

	 });

##How to modify state on the Controller.

As shown above, the expression used to target ( filter ) one or more users relies on a property, where our expression says:

       var expression = function(pre) {
					return pre["first"].age > 10;
	   });

Also, the constructor function of our controller sets the age to 1 ( see above )

     this.age = 1; // 

So, how do we modify this property?  There are two options. One is that you create a method i.e.`setAge` such as:

     firstController.prototype.setAge = function(message) {
			this.age = message.age;
     };


Where our client would do:


     firstController.invoke("setAge",{age:11});

	
The easiest way is to use the following method on the client:

     firstController.setProperty("age",11);

But, the first option, that uses a method, can be recommended, as your are able to do other operations within your method , in this case the `setAge` method.

      


