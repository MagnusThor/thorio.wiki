##ThorIOClient

You will need a ThorIO.Client when connecting to a ThorIO.Engine ( server ) and  the ThorIO.Controller's your provided/registered.   The client is simple itself, it just opens the connection to the endpoints, and controllers. Channels is the thing to have a closer look at.  This client is a WebSocket Client , if you want to connect just just a `socket ` you will need to use the raw socket client https://github.com/MagnusThor/thorio/wiki/Client-(Raw)

 Just reference / install  the JavaScript API 

    <script src="//rawgit.com/MagnusThor/thorio.client/master/src/thorio.client.latest.js">
    </script>

The source code of the thor.io client can be found in the Git repo https://github.com/MagnusThor/thorio.client


##.Factory(url:string,controllers:Array(string)): ThorIO.Client

To connect to a ThorIO.Engine you need to create a client using the .Factory 

    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);

The array of controllers corresponds to the alias defined on the Thor.IO.Controllers registred at the server side ( see Engine & Controller ).  Each controllers (alias) must correspond to the alias if the Controller.


##Events

###.onopen(a:ThorIO.Channel,b:ThorIO.Channel) 

When the connection to the enpoint specified (using .Factory ) is established the `onopen` event will fire and pass 1-n many ThorIO.Channels based on the Controllers specified.  
 

> A ThorIO.Channel instance must not be mixed up with Controller (server ). 

  
     client = new ThorIOClient.Factory("ws://localhost:1337", ["foo","bar"]);
        client.onopen = function (foo,bar) {   

        // connected to to endpoint, now connect the ThorIO.Channel

          foo.connect(); 
          bar.connect()..

	}


The ThorIO.Channels is a key feature that you need to study. See Channels

### .onclose(event:Event) 

Fires when the client's to the endpoint disconnects.

    client.onclose = function () {
  		 // do-op
    };


##Methods

###.getChannel(alias:string) : ThorIO.Channel

To get a channel registred on a client

### .removeController(alias:string):void

Removes the channel registred.

###. close() : void

Close the client connection to the enpoint. Will close all ThorIO.Channels created. 


### .reconnect()

TBD