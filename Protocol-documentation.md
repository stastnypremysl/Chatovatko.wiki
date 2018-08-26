Application uses 3 different protocols. 
(Reason? Easier implementation.)

## Common attributes
All basic trasmission functions are implemented in `Premy.Chatovatko.Libs.DataTransmission`. 
All integers are send in little endian order and strings are send in `UTF-8`.
In `Premy.Chatovatko.Libs.DataTransmission.JsonModels.*` you can find a few classes, which are serialized into Json and send between Client and Server.


Please keep in mind, that TLS 1.2 handshake implemented in .NET Core authenticates only server identity.

## InfoService protocol
Client opens an unencrypted TCP tunnel at port `8470`. Then server sends basic information in Json class about it and closes the connection.

## Godot protocol

## On live protocol
The protocol haven't been implemented yet, but there are plans. It will be used for open direct connection between clients through server for fast transmission of changes of written text.

First of all, client opens TCP connection at `8472`. After TLS 1.2 handshake and server authentication, client sends client id (`int`) of wanted client. Then server and client waits for second client to connect. During that time, each 100ms sends client 1 (`int`) and server answers with 1 (`int`). The waiting can be terminated by sending 0. (`int`)

When the second client connects, the server sends them both 2 (`int`), and pipe their tunnels.

### Direct communication between clients
Both clients sends 1 (`int`) and their text via implemented function every 20 ms. The connection is terminated, when client one of clients sends 0 (`int`).