Please, read [Basic concepts of application](https://github.com/stastnypremysl/Chatovatko/wiki/Basic-concepts-of-application) before reading this.

Server sends blob messages to client encrypted by AES. After decryption descripted [here](https://github.com/stastnypremysl/Chatovatko/wiki/Encryption#aes-key), the clients get "file" (lets call it JsonCapsula) in unparsed form.

## JsonCapsula
This chapter is using this (convention)[https://github.com/stastnypremysl/Chatovatko/wiki/Encoding]. Let's have empty stream s. When is JsonCapsula creating, the JsonType (`int`) is written to s. There are 4 JsonTypes:
* `ALARM = 1` - `{String Date, String Text}`
* `CONTACT = 2` - `{Number PublicId, String UserName, String PublicCertificate, Boolean Trusted, String SendAesKey, String ReceiveAesKey, Boolean AlarmPermission, String NickName}`
* `MESSAGES_THREAD = 3`
* `MESSAGES = 4`
After that, json