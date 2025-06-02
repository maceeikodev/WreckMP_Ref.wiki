# GameEvent
```cs
public class GameEvent
```
Core class for sending data between players. Can be created in singleplayer session too for ease of programming, but sending won't do anything and the callback will never be called.

## Properties
`public int Hash { get; }` - The unique hash of the game event computed from the name.

`public string Name { get; }` - The unique name of the game event assigned in constructor.

`public GameScene TargetScene { get; }` - The target game scene of the game event assigned in constructor.

## Constructors
```cs
public GameEvent(string name, Action<WreckAPI.GameEventReader> callback, WreckAPI.GameScene targetScene = WreckAPI.GameScene.Game);
```
Creates an instance of GameEvent.

`name` - Unique name of the event that will be used for identification.

`callback` - An action to call when the event is received via network.

`targetScene` - Target scene to receive the event in. If it's received when different scene is loaded, the callback won't be called.

## Methods
```cs
public WreckAPI.GameEventWriter Writer();
```
Get a data writer to send the event with body.

**Returns:** An instance of WreckAPI.GameEventWriter.

```cs
public void SendEmpty(ulong target = 0, bool safe = false);
```
Send the game event with no data.

`target` - Steam ID of the event recipient. Setting this to 0 will send the event to all connected players.

`safe` - True means use TCP (safe but slower), false means use UDP (unsafe but faster, max packet size is 1024 bytes!!)

```cs
public void Unregister();
```
Unregisters the event. It will no longer be received.