##Introduction

You will need a `ThorIO.TCPClient` when connecting a client that doesn't support the WebSocket API (protocol)  to a ThorIO.Engine.

The `ThorIO.TCPClient` requires you to set up an Engine.TCPServer - an additional endpoint in the Engine that supports raw socket connections.

Look at the following page https://github.com/MagnusThor/thorio/wiki/Engine.TCPServer-(Server). It contains information about how to set up a TCPServer on the Engine.   

Note, if your environment supports Websockets, use the `WebSocket ` client https://github.com/MagnusThor/thorio/wiki/Client-(WebSocket)

##Installation

There is now an NPM package published. Put this into your` package.json` file

    "dependencies": {
        "thorio-tcpclient": "git://github.com/MagnusThor/thorio.tcpclient.git"
    }

or run `npm install` 

    npm install https://github.com/MagnusThor/thorio.tcpclient.git

The ThorIO.TCPClient can be downloaded from the following repo - https://github.com/MagnusThor/thorio.tcpclient

##Using the ThorIO.TCPClient

####ThorIO.TCPClient(host:string,port:Number,channel:string)

To create a new client and connect to a Controller / Channel, create a new client using;

    var thorIO = require("thorio-tcpclient");
    ...

    var client = new thorIO.TcpClient("localhost","4502", "foo");


##Events

#### .onopen()

The `onopen` event will fire when the client has successfully connected to the endpoint.  You need to call the `.connect() `method otherwise the client won't connect.

#### onclose()

The `onclose` event will fire when the client disconnects from the endpoint.


##Methods

#### .connect()

Connect the client to the endpoint

    var client = new thorIO.TcpClient("localhost","4502", "foo");
    client.onopen = function(){
      console.log("This event will fire after .connect is called...");
    };   
    
    client.connect();

    ...

#### .on(topic:string,fn:Function) 

Adds a listener for the specified `topic`.  `fn` will be called when the server sends a message on the topic.


       on("say", function(message) {
			// server sends a message on the topic 'say' , in this case...
       });


#### .off(topic:string) 

Removes the specified listener `topic`


#### .invoke(topic:string,data:Object)

Invoke a method on the channel (Controller) specified when creating the client.


     client.invoke("say",{message:"Hello world! });



#### .setProperty(string:property,value:any)

Set a property on the channel (Controller) specified when creating the client.

    client.setProperty("age", 11);

In this case the `.age` property of the controller will be set to 11.



##Example

This example creates a client that connects to an endpoint in localhost port 4502. It adds a listener for `say` , and invokes the `sayTo` method on the "foo" Channel (Controller). It also sets the property age to 11.

You should also look at the following page. This page shows how to set up a TCPServer (endpoint ) https://github.com/MagnusThor/thorio/wiki/Engine.TCPServer-(Server)


    var thorIO = require("thorio-tcpclient");

    var client = new thorIO.TcpClient("localhost","4502", "foo");
   
    client.onopen  = function (ci) {

     console.log("connected to enpoint and foo controller/channel", ci);

     
     client.setProperty("age", 11);
       client.on("say", function (data) {
        console.log("say", data);
     });

    setInterval(function () {
        client.invoke("sayTo", {
            message: "foo",
            created: new Date()
        });
    }, 4000);
    };

