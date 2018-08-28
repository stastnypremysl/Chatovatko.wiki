Application provides 2 security layers. The first one is provided by server-client autentication, authorization and connection encryption. But even if the first one fails (for example by secret server misuse), the architecture of application guarantee security and privacy.

The first security layer is descriped in [Protocol documentation](https://github.com/stastnypremysl/Chatovatko/wiki/Protocol-documentation). It is based on `TLS 1.2`.

## Second security layer
Each user has its own chain of [blob messages](https://github.com/stastnypremysl/Chatovatko/wiki/Blob-messages), which is encrypted on server by various AES keys. (each sender has its own AES key) Once blob messages are downloaded, they are decrypted and saved to local database. The blob messages can contain the AES key itself to ensure their readability of future blob messages in chain.
### Trustification analysis

### Client download analysis
For prove of security, we must analyse which informations client downloads, and argue about its safety.
#### Client's UserName and UserId
These informations are used only if client connects first time. If bad UserName is provided by server, nothing really bad happens. If server provides bad UserId, client works as the new account is created.
#### Client's ClientId
When server provides bad ClientId, there can be conflicts in MessagesThreadId between two different clients. So client stops working, but no real security risk at all.
#### AES keys
All AES keys are encrypted by receiver's X509 certificate and signed by sender's X509 certificate. It means, the server is not able to falsificate them. The only thing, it can really do, is a denial of sending it to client.
#### Informations about searched user (UserId, UserName, PemCertificate)
This is the most vulnerable place. Server sends informations about searched user and client must decide about validity of received certificate. Once user decide to trust downloaded information, it is saved as blob message to the chain.
#### Blob messages (SenderId, PublicId, content)
### Client upload analysis
