# Definition
```cs
public class GameEventWriter : System.IO.BinaryWriter
```
An object used to write data to the event body. Inherits from [System.IO.BinaryWriter](https://learn.microsoft.com/en-us/dotnet/api/system.io.binarywriter?view=net-8.0).

# Properties
`public WreckAPI.GameEvent OwnerGameEvent { get; }` - The game event that created this writer.

# Methods
```cs
public void Write(Vector3 vector3);
```
Write Vector3 to the buffer.

`vector3` - The vector3 to write.

```cs
public void Send(ulong target = 0, bool safe = false);
```
Send the packet with current data.

`target` - Steam ID of the event recipient. Setting this to 0 will send the event to all connected players.

`safe` - True means use TCP (safe but slower), false means use UDP (unsafe but faster, max packet size is 1024 bytes!!)