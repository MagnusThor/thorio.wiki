##Introduction

The `ThorIO.TCPServer` is used to create additional endpoints on the Engine - endpoints that "speak" raw sockets, as the core engine relies on a WebSocket; express-ws for instance.  ```ThorIO.TCPServer``` endpoints created will be hosted on a separate port.  But note that all connections, whether they are connected to a WebSocket (Engine) or a ```ThorIO.TCPServer``` will be able to communicate with each other. This enables a web-app and raw-socket implementations to communicate cross protocol.   To establish a raw-socket connection to the Engine and a custom `ThorIO.TCPServer` of your own, you use the `ThorIO.TcpClient`.  Of course you can use "just" host a `ThorIO.TCPServer` if you desire to do so.

###TCPServer(port:Number,next:Function): ThorIO.TCPServer

To set up an a `ThorIO.TCPServer` 

 
     var thorIOServer = new ThorIO.Engine.TCPServer(4502, function (socket, req) {
        thorIO.addConnection(socket);
     });

This will set up an additional endpoint to your engine at port 4502. Each connection will be added to the Engine(base) using the ```addConnection ```method.  






