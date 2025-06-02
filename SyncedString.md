# Definition
```cs
public class SyncedString : WreckAPI.SyncedProperty<string>
```
Creates a string variable, whose value is automatically synced across clients.

# Constructor
```cs
public SyncedString(string uid, bool registerTimer = false);
```
Create an instance.

`uid` - The unique name of the game event used to send updates.

`registerTimer` - Set to true if you're going to use UpdateCooldown, otherwise keep on false to improve performance. Only use UpdateCooldown if you change the value often.