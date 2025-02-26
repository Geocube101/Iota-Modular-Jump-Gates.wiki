**This mod provides a series of variables and methods for interacting with this mod's blocks, jump gates, and constructs.<br />
All properties listed here are for use on upgrade modules IMyUpgradeModule and will fail on any other block type.<br />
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

### IOTA.ModularJumpGatesMod.JumpGateController.FailureDescriptionFor _(`Func<int, string>` - get)_
* Returns the description behind why a jump gate's last jump failed
* See "[GateLastFailureReason](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/PB-API-(Jump-Gate-Controller)#iotamodularjumpgatesmodjumpgatecontrollergatelastfailurereason-keyvaluepairint-bool---get)" to get the attached jump gate's failure code
* Parameters: `failure_code`

### IOTA.ModularJumpGatesMod.JumpGateController.FailureSoundNameFor _(`Func<int, bool, string>` - get)_
* Returns the sound name behind why a jump gate's last jump failed
* This sound name can be directly used in `IMySoundBlock` blocks
* See "[GateLastFailureReason](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/PB-API-(Jump-Gate-Controller)#iotamodularjumpgatesmodjumpgatecontrollergatelastfailurereason-keyvaluepairint-bool---get)" to get the attached jump gate's failure code
* Parameters: `failure_code`, `is_init_phase`

### IOTA.ModularJumpGatesMod.JumpGateController.GateMarkedForClose _(`bool` - get)_
* Checks if the attached jump gate is marked for close
* Gates marked for close may be closed on next tick

### IOTA.ModularJumpGatesMod.JumpGateController.GateClosed _(`bool` - get)_
* Checks if the attached jump gate is closed
* A closed gate should not be used

### IOTA.ModularJumpGatesMod.JumpGateController.GateDirty _(`bool` - get)_
* Checks if the attached jump gate is marked dirty
* Dirty gates will be synced to clients on next tick
* Property cannot be set (use [SetDirty](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/PB-API-(Jump-Gate-Controller)#iotamodularjumpgatesmodjumpgatecontrollergatesetdirty-action---get)) to mark this gate dirty

### IOTA.ModularJumpGatesMod.JumpGateController.GateStatus _(`int` - get)_
* Returns the attached jump gate's status code
* See "[JumpGateLogic](https://github.com/Geocube101/Iota-Modular-Jump-Gates/blob/master/Iota%20Modular%20Jump%20Gates/JumpGateLogic.cs)" for available status codes

### IOTA.ModularJumpGatesMod.JumpGateController.GatePhase _(`int` - get)_
* Returns the attached jump gate's phase code
* See "[JumpGateLogic](https://github.com/Geocube101/Iota-Modular-Jump-Gates/blob/master/Iota%20Modular%20Jump%20Gates/JumpGateLogic.cs)" for available phase codes

### IOTA.ModularJumpGatesMod.JumpGateController.GateLastFailureReason _(`KeyValuePair<int, bool>` - get)_
* Returns the attached jump gate's last failure reason
* The result is a key value pair containing the failure code and whether the failure was during "init" phase
* See "[JumpGateLogic](https://github.com/Geocube101/Iota-Modular-Jump-Gates/blob/master/Iota%20Modular%20Jump%20Gates/JumpGateLogic.cs)" for available failure codes

### IOTA.ModularJumpGatesMod.JumpGateController.GateLocalJumpNode _(`Vector3D` - get)_
* Returns the attached jump gate's construct local jump node
* The jump node constitutes the center of the gate's jump space

### IOTA.ModularJumpGatesMod.JumpGateController.GateWorldJumpNode _(`Vector3D` - get)_
* Returns the attached jump gate's world jump node
* The jump node constitutes the center of the gate's jump space

### IOTA.ModularJumpGatesMod.JumpGateController.GateTrueEndpoint _(`Vector3D?` - get)_
* Returns the attached jump gate's true targeted endpoint
* This endpoint is the undistorted value not modified by gravity and untethered randomness
* This value is null if the gate is not jumping

### IOTA.ModularJumpGatesMod.JumpGateController.GateNodeVelocity _(`Vector3D` - get)_
* Returns a vector representing the calculated velocity of the attached jump gate's jump node

### IOTA.ModularJumpGatesMod.JumpGateController.GatePrimaryPlane _(`PlaneD?` - get)_
* Returns the primary plane of the attached jump gate
* This value is null if the attached gate has no primary plane (usually this means the gate may be invalid or has not been ticked)
* The primary plane is used to calculate the gate's world matrix with the plane's normal being the world matrix "up"

### IOTA.ModularJumpGatesMod.JumpGateController.GateConstructMatrix _(`MatrixD` - get)_
* Returns the world matrix of the attached jump gate's construct

### IOTA.ModularJumpGatesMod.JumpGateController.GateSenderGate _(`KeyValuePair<IMyCubeGrid, long>` - get)_
* Returns the gate currently jumping to this block's attached jump gate
* The result is a key value pair containing the inbound gate's cube grid and gate ID
* These values will be `null` and `-1` respectively if no gate is jumping to this one

### IOTA.ModularJumpGatesMod.JumpGateController.GateConfiguration _(`Dictionary<string, object>` - get)_
* Returns the specified attached jump gate's local configuration variables
* See [Configuration](https://github.com/Geocube101/Iota-Modular-Jump-Gates/blob/master/Iota%20Modular%20Jump%20Gates/Configuration.cs)

### IOTA.ModularJumpGatesMod.JumpGateController.GateJumpEllipse _(`KeyValuePair<MatrixD, Vector3D>` - get)_
* Returns the attached jump gate's jump ellipsoid
* This ellipsoid represents the bounds of the jump space
* The result in a key value pair containing the world matrix and radii of the ellipsoid

### IOTA.ModularJumpGatesMod.JumpGateController.GateShearEllipse _(`KeyValuePair<MatrixD, Vector3D>` - get)_
* Returns the attached jump gate's shear ellipsoid
* This ellipsoid represents the block destruction bounds of the jump space
* If [lenient jumps](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#lenientjumps) is disabled, blocks within this ellipsoid and not within the standard jump ellipsoid will be destroyed
* The result in a key value pair containing the world matrix and radii of the ellipsoid

### IOTA.ModularJumpGatesMod.JumpGateController.GateIsValid _(`bool` - get)_
* Returns if the attached jump gate is valid
* An invalid gate should not be used

### IOTA.ModularJumpGatesMod.JumpGateController.GateIsIdle _(`bool` - get)_
* Returns whether the attached jump gate is idle

### IOTA.ModularJumpGatesMod.JumpGateController.GateIsJumping _(`bool` - get)_
* Returns whether the attached jump gate is jumping
* This is true if a gate is jumping to another or being jumped to by another

### IOTA.ModularJumpGatesMod.JumpGateController.GateIsLargeGrid _(`bool` - get)_
* Returns whether the attached jump gate is constructed from large grid drives

### IOTA.ModularJumpGatesMod.JumpGateController.GateIsSmallGrid _(`bool` - get)_
* Returns whether the attached jump gate is constructed from small grid drives

### IOTA.ModularJumpGatesMod.JumpGateController.GateMaxReasonableDistance _(`double` - get)_
* Returns the attached jump gate's maximum distance such that the power factor does not exceed 1

### IOTA.ModularJumpGatesMod.JumpGateController.GateNodeRadius _(`double` - get)_
* Returns the attached jump gate's lateral jump space radius
* This is equivalent to the X and Z components of the jump space ellipsoid

### IOTA.ModularJumpGatesMod.JumpGateController.GateGridSize _(`MyCubeSize` - get)_
* Returns the attached jump gate's cube grid size

### IOTA.ModularJumpGatesMod.JumpGateController.GateEffectiveEllipse _(`KeyValuePair<MatrixD, Vector3D>` - get)_
* Returns the attached jump gate's effective jump ellipsoid
* This ellipsoid represents the bounds of the jump space used for determining if an entity can be jumped
* This value differs from `GateJumpEllipse` only if the target is another jump gate with a differing ellipsoid size
* The result in a key value pair containing the world matrix and radii of the ellipsoid

### IOTA.ModularJumpGatesMod.JumpGateController.GateName _(`string` - get)_
* Returns the name of the attached jump gate

### IOTA.ModularJumpGatesMod.JumpGateController.GatePrintableName _(`string` - get)_
* Returns the printable name of the attached jump gate
* This value will never be null

### IOTA.ModularJumpGatesMod.JumpGateController.GateJump _(`Action` - get)_
* Activates the attached jump gate

### IOTA.ModularJumpGatesMod.JumpGateController.GateSetDirty _(`Action` - get)_
* Marks the attached jump gate as dirty
* Jump gate will be synced with clients on next tick

### IOTA.ModularJumpGatesMod.JumpGateController.GateCancelJump _(`Action` - get)_
* Cancels an outbound jump on the attached jump gate

### IOTA.ModularJumpGatesMod.JumpGateController.GetGateDrives _(`Action<List<IMyUpgradeModule>, Func<IMyUpgradeModule, bool>>` - get)_
* Gets all drives attached to this block's attached jump gate
* Parameters: `drives`, `filter`

### IOTA.ModularJumpGatesMod.JumpGateController.GetWorkingGateDrives _(`Action<List<IMyUpgradeModule>, Func<IMyUpgradeModule, bool>>` - get)_
* Gets all working drives attached to this block's attached jump gate
* Parameters: `drives`, `filter`

### IOTA.ModularJumpGatesMod.JumpGateController.GetGateJumpSpaceEntities _(`Action<Dictionary<IMyEntity, float>, bool>` - get)_
* Gets all entities within the attached jump gate's jump space
* Entries in the dictionary map an entity with the entities physical mass
* If the second parameter `use_controller_filter` is true, entities will be filtered based on the jump gate controller's [entity filter settings](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Jump-Gate-Controller-Terminal-Options#entity-filter-controls)
* Parameters: `entities`, `use_controller_filter`

### IOTA.ModularJumpGatesMod.JumpGateController.GateEntityValidForJump _(`Func<IMyEntity, bool>` - get)_
* Returns whether the specified entity can be jumped by this gate
* This factors in entity filter settings on the jump gate controller
* Parameters: `entity`

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGateDistanceRatio _(`Func<Vector3D, double>` - get)_
* Calculates the attached jump gate's distance ratio given an endpoint in world space
* Parameters: `endpoint`

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGatePowerFactor _(`Func<double, double>` - get)_
* Calculates the attached jump gate's power multiplier given the distance ratio
* Parameters: `distance_ratio`

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGateRequiredUnitPower _(`Func<Vector3D, double>` - get)_
* Calculates the unit power (in kilowatts per kilogram) required to for the attached jump gate to jump to the specified world coordinate
* Parameters: `endpoint`

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGateTotalRequiredPower _(`Func<Vector3D?, bool?, double?, double>` - get)_
* Calculates the total required power (in megawatts) for the attached jump gate to jump to the specified endpoint
* Any parameter not supplied or null will be calculated based off current gate values
* Parameters: `endpoint`, `is_targeting_gate`, `jump_space_mass`

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGateRequiredDrives _(`Func<double, int>` - get)_
* Calculates the minimum number of drives required to jump the specified distance (in meters) with a power factor no more than 1
* Parameters: `distance`

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGateTotalAvailableInstantPower _(`Func<double>` - get)_
* Calculates the attached jump gate's total available instant power in megawatts
* Instant power is the sum of the attached gate's stored drive charge and construct capacitors

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGateTotalPossibleInstantPower _(`Func<double>` - get)_
* Same as `CalculateGateTotalAvailableInstantPower` but will factor in non-working drives and capacitors

### IOTA.ModularJumpGatesMod.JumpGateController.CalculateGateTotalMaxPossibleInstantPower _(`Func<double>` - get)_
* Same as `CalculateGateTotalPossibleInstantPower` but will factor in capacitors set to discharge mode

### IOTA.ModularJumpGatesMod.JumpGateController.GateMatrix _(`Func<bool, bool, MatrixD>` - get)_
* Calculates the attached jump gate's world matrix
* Parameters: `use_endpoint`, `use_normal_override`
