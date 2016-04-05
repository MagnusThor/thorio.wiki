#How to connect a client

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

     

    };


as you see above foo will be provided by the onopen event, foo in this case will channel to the Controller, it's on the channel ( foo ) you can add listeners and invoke methods that your controller (FooController) exposes.  Going back to the "[How to create controllers](https://github.com/MagnusThor/thorio/wiki/How-to-create-controllers)" there is one metod named `sendMessage(message)` , so lets start look how we use the channel then.

##Using the channel ..

TBD





 


