#Guide - Controllers and more..

This page contains samples of the main concept of thor.io,hopefully they will bring some light to the thing.


##Start by creating a contoller (base)


The contoller is a server side module that your clients creates a channel to, a channel can be considered an instance of the controller.

Lets create a namespace for our controllers.

    var MyControllers = {};


A controller must implement the following members 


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

## Adding methods to the controller

If we extend the code above with a function called `sendMessage` we will have a method that our clients can .invoke

   
		
		firstController.prototype.sendMessage = function(message){

		});
			
where client would then do the following

    
     firstController.invoke("sendMessage",{name:"John Doe", age:45,gender:male}"); 


## How to broadcast a message to all clients?

Lets say that our `sendMessage` method above, the method that we added above to our controller needs to send the message forward to "all clients" connected to the engine and our "firstController", then we use the `.invokeToAll` method.
 
     firstController.prototype.sendMessage = function(message){

			this.invokeToAll(messsage,"gotMessage",
			this.alias); // <--- look here

	 });

When a messages hits the sendMessage methodm we just forward it on a new topic "`gotMessage`" 

So, our client the needs a listener , for `gotMessage` 


      firstController.on("gotMessage", function(message) {
				// got a message (object) that say's  
               // {name:"John Doe", age:45,gender:male}  
	  });      

## How to send back a message to to callee?

Let us continute use the sendMessage method we created , and want to pass a message back to the callee, the callee is the client invokeing the method.

      firstController.prototype.sendMessage = function(message){

			this.invokeToAll(messsage,"gotMessage",this.alias);

			this.invoke({message:"Send to all completed"},
			"receipt",this.alias) ; // <--- look here

	 });
  
as you see we added another statement `.invoke` , this method send *only* to the callee.  In this case a message saying "send to completed" using a `topic` of "receipt" , so or client can then "listen" to..

      firstController.on("receipt", function(message) {
			// do stuff with the receipt				
	  }); 


##How to target one or more users ?

The most efficient way to filter & target clients is to use the concept of state , state is based on properties on the controller that the Engine evaluates when sending messages.   By using the .invokeTo method and 1-n properties you can filter who to send the particular message to.    Lets say that our controller has a property named `age`  , lets go back to our controller first.

 And by adding a property .age to our constructor function as follows:

        var firstController = function (client) {

	        this.alias = "first"; // mandatory member
	        this.client = client; // mandatory member

			this.age = 1; // <--- the property of yours...
	      
	     };


Lets add another method to our controller name `sendMessageTo` , but we will need an expression that filters out our "targets" , lets sat that we just want to target clients that has ane age greater than ( `age > 10` )

    firstController.prototype.sendMessageTo = function(message){
	
			var expression = function(pre) {
				
					return pre["first"].age > 10;
	
			});

		this.invokeTo(expression,message,"gotMessage") <-- look here

	 });

##How to modify state on the Controller ?

As showen above , the expression used to target ( filter ) on or more users relys on a property, where our expression says;

       var expression = function(pre) {
					return pre["first"].age > 10;
	   });

as well as pur contstructor function of our controller sets the age to 1 ( se above )

     this.age = 1; // 

So, how do we modify this property?  There is two options, one is that you create a method i.e  setAge such as;

     firstController.prototype.setAge = function(message) {
			this.age = message.age;
     };


Where our client would do;


     firstController.invoke("setAge",{age:11});

	
But the easiset way us to use the following method on the client;

     firstController.setProperty("age",11);

But, the first options that uses a method, can be recomened, as your are able to do other operations within your method , in this case the `setAge` method

      


