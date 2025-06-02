# Definition
```cs
public class SyncedColor : WreckAPI.SyncedProperty<Color>
```
Creates a Color variable, whose value is automatically synced across clients.

# Fields
`public float tolerance;` - When new value is set, if the sum of differences of all channels summed up are bigger than this value the event is sent.

# Constructor
```cs
public SyncedColor(string uid, bool registerTimer = false);
```
Create an instance.

`uid` - The unique name of the game event used to send updates.

`registerTimer` - Set to true if you're going to use UpdateCooldown, otherwise keep on false to improve performance. Only use UpdateCooldown if you change the value often.