#Channel

The concept of ThorIO.Channels can briefly be described as follows.  A channel can be considered as a client instance of the ThorIO.Controller. When a client connects to the Engine and the specified controller, the server will create an instance of the controller and establish a channel to the client.

##Introduction

Let's say that you have a ThorIO.Controller named "foo" hosted on localhost:1337. Then we would create the Client (see client) using the `.Factory`

    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo","bar"]);

The `.Factory` will then fire the `.onopen` event and provide you with 1-n many channels. Depending on the number of controllers specified, in this case `["foo","bar"]`, The Factory will then give us a channel to "foo" and one for "bar"

     client.onopen = function (foo,bar) {
        foo.connect();
        // do other ops...
     };

### Communication patterns

ThorIO supports two different communication patterns - RPC and Publish & Subscribe. See sections below.

##Events

### .onopen(Object:ClientInfo) 

When the Engine is successfully created the Thor.IO Channel will send back an object the includes `ConnectionInfo`

Where foo is the Channel (see above)

      foo.onopen = function (connectionInfo) {
                    console.log("foo Channel ", connectionInfo);
      };

Note that `.connect` will need to be called first (see below )

### .onclose()

This fires when the ThorIO.Controllers call `.close` or the client calls `.close`

##Methods

### 

### .connect()

When the channel is created, you need to call `.connect`() to be able to use it. When `.connect` is called the `onopen` event will fire.


    client.onopen = function (foo,bar) {
        foo.connect();
       
     };

### .close()

This closes the channel and removes the ThorIO.Controller instance on the server. `onclose` will fire the `onclose` event.

## RPC

One of the communication patterns of ThorIO is the RPC pattern.  If you choose to adopt the RPC pattern you use `invoke`, `invokeToAll` and `invokeTo` methods to invoke/call methods on your ThorIO.Controller.  To add and remove listeners on the client use `on` and `off` . As you can pass an expression or filter on a state declared by each client connected, you are able to target specific clients based on state, so the implementation of RPC in ThorIO can be considered as an extension of RPC.


### .invoke(topic:string,data:Object) : void

 To invoke / call a method on ThorIO.Controller use `.invoke`, where topic is the name of the method and data is the arguments/parameters.

Let's say that the ThorIO.Controller (server) has a method named "say". Then we would do the following on our ThorIO.Channel

     foo.invoke("say", { message: this.value, created: new Date() });


Where our ThorIO.Controller would look like this or similar:


    // send a message to callee
  
    fooController.prototype.say = function (data, controller, topic) {
        this.invoke({message: data.message,
        created: data.created,age: this.age }, "say", this.alias);
    };

### .on(topic:string,fn:Function) : void

To add a listener for a topic on the ThorIO.Channel

      foo.on("say", function (message) {
          // do stuff with the message recieved 
		  // from the server controller 
      
     });

An optional way of adding a listener can look like this:


     foo.say = function(message) { .. }

### off(topic:string) : void

To remove a listener (stop receiving messages)

    foo.off("say");  // will not deal with the topic anymore...

### .setProperty(name:string,data:Object)

TBD

##Publish & Subscribe

In addition to the RPC pattern mentioned above you can use a publish & subscribe pattern.  The publish & subscribe pattern of ThorIO is similar to the RPC implementation, but the main difference is that the ThorIO controller always ensures that the specific client connected has a valid subscription before sending the information. 

### .subscribe(topic:string,fn:Function) 

To establish / register a subscription on the channel, call subscribe. This will notify the server (controller) that the client subscribes to the specified topic.

    foo.subscribe("news", function(news) {
		// do ops with the news when the server publishes....
    });

### .unsubscribe(topic:string )


### .publish(...)

See invoke.  There is no specific method implemented, just use invoke.


    foo.invoke("news",{headline:"foo"});




