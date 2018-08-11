The application has been designed for providing real privacy to it's users. There are many security layers, which may make leakage of sended messages during transmission between users impossible.

Server and user has it's own p12 certificate. Server and user can use their own certificates, but by default there are generated certificates with RSA 4096 key.

After registration and first connection, client's and server's are verified during each handshake. (inicialization part of connection)

# Server side
Server is verify
