Please, read [Basic concepts of application](https://github.com/stastnypremysl/Chatovatko/wiki/Basic-concepts-of-application) before reading this.

Server sends blob messages to client encrypted by AES. After decryption descripted [here](https://github.com/stastnypremysl/Chatovatko/wiki/Encryption#aes-key), the clients get "file" (lets call it JsonCapsula) in unparsed form.

## JsonCapsula