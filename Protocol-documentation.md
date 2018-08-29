Application uses 3 different protocols. 
(Reason? Easier implementation.)

## Common attributes
 
All protocols uses this [convension](https://github.com/stastnypremysl/Chatovatko/wiki/Encoding). In the same place you can find Json convention.

In `Premy.Chatovatko.Libs.DataTransmission.JsonModels.*` you can find a few classes, which are serialized into Json and send between Client and Server.


Please keep in mind, that TLS 1.2 handshake implemented in .NET Core authenticates only server identity.

## InfoService protocol
This protocol is for sending basic information about server to unregistered client.

Client opens an unencrypted TCP tunnel at port `8470`. Then server sends basic information `{String name, String PublicCertificate, Boolean PasswordRequired}` and closes the connection. `PublicCertificate` is catenated `pem` certificate file of server.

## Godot protocol
This is the main protocol of the application.

First of all, a client opens the TCP tunnel at port `8471` TLS 1.2 handshake is initiated and server autheticated. Then the server receives Json capsula `{String? UserName, String PemCertificate, Number? ClientId, String? ServerPassword}`, generates 32 random bytes, encrypt them using the client's public key a sends them to the client. The client sends decrypted bytes back and the server verifies the sequence. If the sequance is not equal, the server sends back Json with error and closes the connection. `{String? Errors, Boolean Succeeded = false}` Server can also verify password, if required.

Now, the client and server are authenticated. Server verifies if the public certificate has been already registred to server and if not, it tries to register the user. The server also register the new client when is connected first time. (it won't send any ClientId) When an error occures, it is send back to user and the connection is terminated. `{String? Errors, Boolean Succeeded = false}`

If everything is ok, the server sends back informations about the client and the user. `{Boolean NewUser, Boolean Succeeded = true, Number UserId, String UserName, String? Errors, Number ClientId, String? SelfAesKey}`

`SelfAesKey` is encoded AesKey by base64 and is sended iff new `ClientId` is generated. New `ClientId` is generated iff client has send none.

After that client becomes a master of connection and can send these commands (`int`):
### TRUST_CONTACT
Client sends user id (`int`) of user, who is wanted to be trustificate. 
When the client doesn't have saved AES key for sending, 1 (`int`) is sended, a new AES key is generated, encrypted and signed by public key of recepient and send to server by client. Otherwise 0 (`int`) is sended.

If client sends new aes key even if server has it saved, server ignores it.
### UNTRUST_CONTACT
Client sends user id (`int`) of user, who is wanted to be distrustificate.
### SEARCH_CONTACT
Client sends Json capsula with user id, user name or certificate hash in base64. `{Number? UserId, String? UserName, String? CertificateHash}` If found, server returns capsula with information about user. `{Number UserId, String UserName, String PemCertificate, Boolean Succeeded = true}` If not, server returns `{Boolean Succeeded = false}`
### PULL
Client sends Json file with list of users, whose AES keys for receiving are wanted. `{Array AesKeysUserIds [Number]}` After that, server sends list of users, whose AES keys are available and will be sended, and list of meta blob messages (their public ids and sender ids). `{Array Messages[{Number PublicId, Number SenderId}], Array AesKeysUserIds[Number]}` Then the keys (`byte[]`) and blob messages (`byte[]`) are sended.

Server always sends Messages ordered by priority desc, id asc.
### PUSH
Client sends Json capsula with list of recepient user Ids of blob messages, which will be send, and public Ids of messages, which have to be deleted. `{Array PushMessages[{Number RecepientId, Number Priority}], Array MessageToDeleteIds[Number]}` The server deletes only messages, which are owned by client. After that, server receives blob messages. (`byte[]`) Finally, the server sends back the new public ids of pushed blob messages. `{Array MessageIds[Number]}`
### END_CONNECTION
After this command, the connection is terminated.

## On live protocol
The protocol haven't been implemented yet, but there are plans. It will be used for open direct connection between clients through server for fast transmission of changes of written text.

First of all, client opens TCP connection at `8472`. After TLS 1.2 handshake and server authentication, client sends client id (`int`) of wanted client. Then server and client waits for second client to connect. During that time, each 100ms sends client 1 (`int`) and server answers with 1 (`int`). The waiting can be terminated by sending 0. (`int`)

When the second client connects, the server sends them both 2 (`int`), and pipe their tunnels.

### Direct communication between clients
Both clients sends 1 (`int`) and their text encrypted by their AES keys via implemented function each time, the change has been done. The connection is terminated, when client one of clients sends 0 (`int`).