##Introduction

The `ThorIO.TCPServer` is used to create additional endpoints at on the Engine, endpoints that "speaks" raw sockets, as the core engine rely on a WebSocket,express-ws for instance.  ThorIO.TCPServer endpoints created will be hosted on a separate port.  But note that all connections, no matter if they are connected to a WebSocket (Engine) or a ThorIO.TCPServer will be able to communicate to each other. This enables the a web-app , and raw-sockets implementations to communicate cross protocol.   To establish a raw-socket connection to the Engine and a custom `ThorIO.TCPServer` of yours you use the `ThorIO.TcpClient`.  Of course you can use "just" a `ThorIO.TCPServer` if you desire to do so.

###TCPServer(port:Number,connection:Function): ThorIO.TCPServer

To set up an a `ThorIO.TCPServer` 

 
     var thorIOServer = new ThorIO.Engine.TCPServer(4502, function (socket, req) {
        thorIO.addConnection(socket);
     });

This will set up an additional endpoint to your engine at port 4502,  each connection will be added to the Engine(base) 






