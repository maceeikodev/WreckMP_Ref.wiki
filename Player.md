# Definition
```cs
public class Player
```
A player that is connected to the session.

# Properties
`public GameObject PlayerModel { get; }` - The root of the player model.

`public ulong SteamID { get; }` - Steam ID of the player.

`public string PlayerName { get; }` - The Steam name of the player.

`public Vector3 HeadPos { get; }` - The player's head position.

`public Transform LeftHandOverrideIK { get; set; }` - Set overriding inverse kinematics target pivot for left hand - useful when you want to make the player hold custom objects

`public Transform RightHandOverrideIK { get; set; }` - Set overriding inverse kinematics target pivot for right hand - useful when you want to make the player hold custom objects