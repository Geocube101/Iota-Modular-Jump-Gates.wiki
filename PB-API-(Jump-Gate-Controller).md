**This mod provides a series of variables and methods for interacting with this mod's blocks, jump gates, and constructs.
All properties listed here are for use on upgrade modules IMyUpgradeModule and will fail on any other block type
For an example program, see ""**

# Jump Gate Controller Properties
These properties are available on jump gate controller blocks only
Use outside of these will result in an error

### IOTA.ModularJumpGatesMod.JumpGateController.SelectedWaypoint _(`KeyValuePair<object, int>` - get/set)_
* Returns a pair containing the waypoint object and type of waypoint
* If type of waypoint is `NONE` (0) or `SERVER` (4) the object is null
* If type of waypoint is `JUMP_GATE` (1) the object is a long array containing the cube grid ID and gate ID in that order
* If type of waypoint is `GPS` (2) the object is a Vector3D world coordinate
* If type of waypoint is `BEACON` (3) the object is a long array containing the cube grid ID and beacon ID in that order
* The above types and their associated objects must also be preserved when setting this value

### IOTA.ModularJumpGatesMod.JumpGateController.IsSteamFactionRelationValid _(`Func<ulong, bool>` - get)_
* Checks if the specified steam identity can jump to this controller's jump gate
* Parameters: `steam_id`

### IOTA.ModularJumpGatesMod.JumpGateController.IsPlayerFactionRelationValid _(`Func<long, bool>` - get)_
* Checks if the specified player identity can jump to this controller's jump gate
* Parameters: `player_id`

### IOTA.ModularJumpGatesMod.JumpGateController.AttachedJumpGate _(`long` - get)_
* Returns this controller's attached jump gate or `-1` if no gate is attached
