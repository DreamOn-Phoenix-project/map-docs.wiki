A token is an 8-byte type which compresses a string of up to 12 characters from a limited charset into 8 bytes.

Available characters are `\0`; 0-9; a-z; and _.

TODO: Explain converting from/to this type.

[Here's a C# struct](https://github.com/sk-zk/TruckLib/blob/master/TruckLib/Token.cs) for this type.