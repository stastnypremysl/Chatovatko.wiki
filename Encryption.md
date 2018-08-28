Application provides 2 security layers. The first one is provided by server-client autentication, authorization and connection encryption. But even if the first one fails (for example by secret server misuse), the architecture of application guarantee security.

The first security layer is descriped in [Protocol documentation](https://github.com/stastnypremysl/Chatovatko/wiki/Protocol-documentation). It is based on `TLS 1.2`.

## Second security layer
### Server-client transsmision analysis
For prove of security, we must analyse which informations client downloads, and argue about its safety.
#### Client's UserName and UserId
#### Client's ClientId
#### AES keys
#### Informations about searched user (UserId, UserName, PemCertificate)
#### Blob messages (SenderId, PublicId, content)
