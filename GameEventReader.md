# Definition
```cs
public class GameEventReader : System.IO.BinaryReader
```
An object used to read data from the event body. Inherits from [System.IO.BinaryReader](https://learn.microsoft.com/en-us/dotnet/api/system.io.binaryreader?view=net-8.0).

# Properties
`public ulong Sender { get; }` - Steam ID of the sender.

`public int Length { get; }` - The total length of the data in bytes.
# Methods
```cs
public Vector3 ReadVector3();
```
Read Vector3 from the current stream position.

**Returns:** The parsed Vector3.

```cs
public int UnreadLength();
```
Calculates the unread bytes in the stream.

**Returns:** Total bytes that haven't been read yet.