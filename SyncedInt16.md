# Definition
```cs
public class SyncedInt16 : WreckAPI.SyncedProperty<short>
```
Creates a Int16 (short) variable, whose value is automatically synced across clients.

# Fields
`public short tolerance;` - When new value is set, if the difference is bigger than this value the event is sent.

# Constructor
```cs
public SyncedShort(string uid, bool registerTimer = false);
```
Create an instance.

`uid` - The unique name of the game event used to send updates.

`registerTimer` - Set to true if you're going to use UpdateCooldown, otherwise keep on false to improve performance. Only use UpdateCooldown if you change the value often.