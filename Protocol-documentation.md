Application uses 3 different protocols. 
(Reason? Easier implementation.)

# Common attributes
All basic trasmission functions are implemented in `Premy.Chatovatko.Libs.DataTransmission`. 
All integers are send in little endian order and strings are send in `UTF-8`.
In `Premy.Chatovatko.Libs.DataTransmission.JsonModels.*` you can find a few classes, which are serialized into Json and send between Client and Server.

# InfoService protocol
Client opens an unencrypted TCP tunnel at port 8470. Then server sends basic information in Json class about it and closes the connection.

# Godot protocol