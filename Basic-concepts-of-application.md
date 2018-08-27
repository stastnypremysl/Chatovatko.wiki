The application has been designed for providing real privacy to it's users. There are many security layers, which may make leakage of sended messages during transmission between users impossible.

Server and user has it's own p12 certificate. Server and user can use their own certificates, but by default there are generated certificates with RSA 4096 key.

After registration and first connection, client's and server's are verified during each handshake. (inicialization part of connection)

## Server functions
A server primary function is backuping and distribution of
* User list and their public certificates
* Encrypted AES keys and their signs
* Trust relationships
* Encrypted messages

Server also provides tcp tunnel service for on live communication with low latency.

## Client
Client gets and save almost all information to server in form of encrypted blob messages. Server never know, what they are about.

When client connects, all blob messages are **chronologically** downloaded and parsed. Almost all changes generates new blob message, which is self-sended and sended to receiver (if there is some).

