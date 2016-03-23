##Introduction

TBD

##Installation

There is now NPM package published, put this into your` package.json` file

    "dependencies": {
        "thorio-tcpclient": "git://github.com/MagnusThor/thorio.tcpclient.git"
    }

or run `npm install` 

    npm install https://github.com/MagnusThor/thorio.tcpclient.git

The ThorIO.TCPClient can be downloaded from the following repo - https://github.com/MagnusThor/thorio.tcpclient

##Using the ThorIO.TCPClient

####ThorIO.TCPClient(host:string,port:Number,channel:string)

To create a new client and connect to a Controller / Channel create a new client using;

    var thorIO = require("thorio-tcpclient");
    ...

    var client = new thorIO.TcpClient("localhost","4502", "foo");






