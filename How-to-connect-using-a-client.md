#How to connect a client

This page shows how to connect a WebSocket (i.e. a browser) to an Engine in a controller.   Our server is expected to run on localhost and port 1337, so our url will be ws://localhost:1337

###Get the client

Reference / download the following Javascript and add it to your web-app

    <script src="//rawgit.com/MagnusThor/thorio.client/master/src/thorio.client.latest.js">
    </script>

The source code can be found in the following repo https://github.com/MagnusThor/thorio.client 

###Create a client and connect to the endpoint and controller

Create a client using the `.Factory` as shown below:

    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);

This will give us a client connected to the Engine hosted at ws://localhost:1337 (first argument). Each `alias` specified in the second argument (array of strings) represents the controllers we want to be able to connect to. If we followed the "How to create a server" example, we added one named "foo", so lets connect to that one.   When connecting to several controllers you just pass the alias i.e.  `["foo","bar"]`


We also need to hook up a listener for the `onopen` event - an event that fires when the client successfully connects to the Engine (server). 


     
    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);

    
    client.onopen = function(foo) {

     

    };


As you see above, foo will be provided by the onopen event. `foo` in this case will channel to the Controller. It's on the channel (foo) and you can add listeners and invoke methods that your controller (FooController) exposes.  Going back to the "[How to create controllers](https://github.com/MagnusThor/thorio/wiki/How-to-create-controllers)" there is one method named `sendMessage(message)`  so let's start looking at how we use the channel then.

##Using the channel ..

TBD





 


