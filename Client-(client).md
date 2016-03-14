##ThorIOClient

You will need a ThorIO.Client when connecting to a ThorIO.Engine ( server ) and  the ThorIO.Controller's your provided/registred.  

 Just reference / install  the JavaScript API 

       <script src=".thorio.client.latest.min.js"></script>


##.Factory(url:string,controllers:Array(string)): ThorIO.Client

To connect to a ThorIO.Engine you need to create a client using the .Factory 

    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);

The array of controllers corresponds to the alias defined on the Thor.IO.Controllers registred at the server side ( see Engine & Controller ).  Each controllers (alias) must correspond to the alias if the Controller.


##Events

###.onopen(a:ThorIO.Channel,b:ThorIO.Channel) : Event

When the connection to the enpoint specified (using .Factory ) is established ( ready ) the `onopen` event will fire and pass 1-n many ThorIO.Channels.
 
> 
> A ThorIO.Channel instance must not be mixed up with Controller (server ). 

  
     client = new ThorIOClient.Factory("ws://localhost:1337", ["foo","bar"]);
        client.onopen = function (foo,bar) {   

        // connected to to endpoint, now connect the ThorIO.Channel

          foo.connect(); 
          bar.connect()..

	}

The ThorIO.Channels is a key feature that you need to study. See Channels

##Methods

###.getChannel(alias:string) : ThorIO.Channel

To get a Channel registred on a client

### .removeController(alias:string):void

Removes the channel registred.

###. close() : void

Close the clien connection. 