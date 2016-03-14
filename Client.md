#ThorIOClient

You will need a ThorIO.Client when connecting to a ThorIO.Engine ( server ) and  the ThorIO.Controller's your provided/registred.

 Just reference / install  the JavaScript API 

       <script src=".thorio.client.latest.min.js"></script>


##.Factory(url:string,controllers:Array(string)): ThorIO.Client

To connect to a ThorIO.Engine create a client using the .Factory 

    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);

The array of controllers corresponds to the Controllers registred at the server side ( see Engine & Controller ).


##Events

###.onopen(a:ThorIO.Controller,b:ThorIO.Controller) : Event

When the connection to the enpoint specified when creating the client (using .factory ) is established ( ready ) the onopen event will fire and pass 1-n many *client instances of ThorIO.Controller* . A client controller instance must not be mixed up with  Controller (server ) 

  
     client = new ThorIOClient.Factory("ws://localhost:1337", ["foo","bar"]);
        client.onopen = function (foo,bar) {   

        // connected to to endpoint, now connect the Controller

          foo.connect(); 
          bar.connect()..

	}

##Methods

###.getController(alias:string) : ThorIO.Controller

To get a controller registred on a client

### .removeController(alias:string):void

Removes the controller registred.

##Properties

## Client instances of ThorIO.Controllers

TBD
