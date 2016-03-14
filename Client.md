#Client

You will need a ThorIO.Client when connecting to a ThorIO.Engine ( server ) and  the ThorIO.Controller's your provided/registred.

 Just reference / install  the JavaScript API 

       <script src=".thorio.client.latest.min.js"></script>


##ThorIOClient.Factory(url:string,Array(string)): ThorIO.Client

To connect to a ThorIO.Engine create a client using the .Factory 

    var client = ThorIOClient.Factory("ws://localhost:1337", ["foo"]);


##ThorIO.Client 

An ThorIO.Client is created by the .factory ( see above ) 

## #ThorIO.Client events

###.onopen(a:ThorIO.Controller,b:ThorIO.Controller) : Event

When the connection to the enpoint specified when creating the client (using .factory ) is established ( ready ) the onopen event will fire. Each ThorIO.Controller provider will be passed as 1-n arguments.

  
     client = new ThorIOClient.Factory("ws://localhost:1337", ["foo","bar"]);
        client.onopen = function (foo,bar) {   

        // connected to to endpoint, now connect the Controller

          foo.connect(); 
          bar.connect()..

	}



