This is the convention about writing primitive type to `stream`. Protocol and blob messages always use it. There are some situations in program, when other convensions are used, but they will be explicitally signed in documentation. The convention uses always little endian.

### Write number
All numbers are written in little endian order into stream.

### Write `byte[]`
First of all, the number of bytes to receive is sended (`int`) and after it bytes itself.

### Write string /json/
All strings are encoded to UTF-8 and then send as `byte[]`.