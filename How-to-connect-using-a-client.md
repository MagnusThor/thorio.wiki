This page shows how to connect a WebSocket ( i.e a browser ) to an Engine an a controller.   Our server is expected to run on localhost and port 1337 , so our url will be ws://localhost:1337

###Get the client

Reference / download the following Javascript and a it to your web-app

    <script src="//rawgit.com/MagnusThor/thorio.client/master/src/thorio.client.latest.js">
    </script>

The source code can be found in the following repo https://github.com/MagnusThor/thorio.client 

###Create a clinent and connect to the endpoint and controller

Create a client using the .Factory as shown below

    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);

This will give us a client connected to the Engine hosted at ws://localhost:1337 (first argument) , each `alias` specified in the second argument (array of strings) is represents the controllers we want to be able to connect to. If we followed the "How to create a server" example , we added one named "foo", so lets connect to that one.   When connecting to several controllers you just pass the alias .ie  `["foo","bar"]`


We also need to hook up a listener for the onopen event, and event that fire when the client successfully connected to the Engine (server ) 


     
    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);

    
    client.onopen = function(foo) {
     
     	console.log("connected to the Engine", foo); // < foo is your channel 

    };


as you see above `foo` will be provided by the onopen event, # foo # in this case will channel to the Controller, it's on the channel ( foo ) you can add listeners and invoke methods that your controller (FooController) exposes.  Going back to the "[How to create controllers](https://github.com/MagnusThor/thorio/wiki/How-to-create-controllers)" there is one metod named `sendMessage(message)` , so lets start look how we use the channel then. 

##Using the channel  ( controllers )

First of all we need to connect the client by calling the .connect method to connect to client do the "controller" , when a sucesssfull connection is the .onopen event on the channel will fire. This brings us tho the following code.


     var client = new ThorIOClient.Factory("ws://localhost:1337", ["foo"]);
         client.onopen = function (foo) {

            console.log("connected to the Engine", foo);

              foo.onopen = function (ci) {

                    console.log("connect called on foo..",ci);

             };
            foo.connect();  <-- look at here
         };


So when the `onopen` event has fired we can invoke methods, set properties and add listeners on our Controller using the channel. 
 

###add a listener to the channel  


By addding an listner to the channel, in this case the `foo` channel our client can receive and dispatch the inbound messages (objects).  So lets say we want to add a listener for the topic of "`gotMessage`" (https://github.com/MagnusThor/thorio/wiki/How-to-create-controllers#how-to-broadcast-a-message-to-all-clients). In other words we know that our server may send us a message in that particular topic.


     foo.on("gotMessage", function(message){
			console.log("got a message " , message);
	 } 

This would give us a implementation such as this -

         var client = new ThorIOClient.Factory("ws://localhost:1337", ["foo"]);
         client.onopen = function (foo) {

            console.log("connected to the Engine", foo);

              foo.onopen = function (ci) {

                    console.log("connect called on foo..",ci);

             };
               
             foo.on("gotMessage", function(message) {         <-- look at here
			    console.log("got a message " , message);
	         }; 

            foo.connect();  
         };


###Call a method on th controller using the channel

We know that our controller ,the controller which our channel "uses" , our controller has a method named `sendMessage(message:Object)`.  So lets add some code to out client.  
Let us assume thar our "webapp" has a button named send message that is the 'trigger' or our call.


     document.querySelector("#my-btn").addEventListener("click", function(){

			foo.invoke("sendMessage", {txt:"Hello world!", size:10, age:100});

     });

In this case the sendMessage method will be called with the following arguments `{txt:'Hello world!", size:10, age:100}`  and as the controller of ours ( server side ) does a `invokeToAll` on the topic of `gotMessage` our listner will fire .


##Summary

This how to shows how we connect our client to the Engine and creates a channel to the fooController ( alias i foo ) , adds a few listeners as well at it can `invoke` (send a message ) on the controller. This will end up with a "complete" source code that look like this:

    <!DOCTYPE html>
    <html>
    <head>
	<meta charset="utf-8" />
	<title></title>
    </head>
    <body>
	<h1>Demo</h1>
	<button id="my-btn">Send message</button>
	<div id="messages"></div>

	 <script src="//rawgit.com/MagnusThor/thorio.client/master/src/thorio.client.latest.js">
    </script>

	<script>
		var client;
		document.addEventListener("DOMContentLoaded", function() {
			var client = new ThorIOClient.Factory("ws://localhost:1337", ["foo"]);
			client.onopen = function(foo) {
				console.log("connected to the Engine", foo);
				foo.onopen = function(ci) {
					console.log("connect called on foo...", ci);
				};
				foo.on("gotMessage", function(message) {
					var pre = document.createElement("pre");
					pre.textContent = JSON.stringify(message);
					document.querySelector("#messages").appendChild(pre);
				});
				document.querySelector("#my-btn").addEventListener("click", function() {
					foo.invoke("sendMessage", {
						txt: "Hello world!",
						size: 10,
						age: 100
					});
				});
				foo.connect();
			};
		});
	</script>
    </body>
    </html>
 



