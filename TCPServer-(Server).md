##TCPServer(port:Number,connection:Function): ThorIO.TCPServer

TBD


 
     var thorIOServer = new ThorIO.TCPServer(4502, function (socket, req) {
        thorIO.addConnection(socket);
     });

