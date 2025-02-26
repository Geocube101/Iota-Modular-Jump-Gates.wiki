**This mod provides a series of variables and methods for interacting with this mod's blocks, jump gates, and constructs.<br />
All properties listed here are for use on upgrade modules IMyUpgradeModule and will fail on any other block type.<br />
For an example program, see ""**

# Jump Gate Drive Properties
These properties are available on jump gate drive blocks only<br />
Use outside of these will result in an error

### IOTA.ModularJumpGatesMod.JumpGateDrive.MaxRaycastDistance _(`double` - get)_
* Returns the maximum distance (in meters) of this drive's raycast ray
* This value is determined from things like construct collision and will not be greater than [DriveRaycastDistance](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#driveraycastdistance)

### IOTA.ModularJumpGatesMod.JumpGateDrive.WattageSinkOverride _(`double` - get)_
* Returns the current value (in megawatts) of this drive's wattage sink override
* The wattage sink override adds an additional amount of power draw on top of the drive's base power draw

### IOTA.ModularJumpGatesMod.JumpGateDrive.CurrentWattageSinkInput _(`double` - get)_
* Returns the actual input value (in megawatts) of this drive's wattage sink override
* Unlike the previous value, this value returns the actual amount of power drawn (minus the base power draw) in megawatts

### IOTA.ModularJumpGatesMod.JumpGateDrive.JumpGateID _(`long` - get)_
* Returns the ID of the attached jump gate or -1 if this drive is not part of a jump gate

### IOTA.ModularJumpGatesMod.JumpGateDrive.DriveEmitterColor _(`Color` - get)_
* Returns the current color of this drive's emitter emissive
* This emissive is at the front of the drive and glows when the jump gate is enabled
* This emissive color is controlled by the selected animation and attached controller's [Effect Color Shift](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Jump-Gate-Controller-Terminal-Options#effect-color-shift)

### IOTA.ModularJumpGatesMod.JumpGateDrive.RaycastEndpoint _(`Func<double, Vector3D>` - get)_
* Returns the world coordinate indicating the end of this drive's raycast ray
* The end of the raycast ray is the start of the ray plus the drive's facing direction
* Parameters: `distance`

### IOTA.ModularJumpGatesMod.JumpGateDrive.RaycastStartpoint _(`Func<Vector3D>` - get)_
* Returns the world coordinate indicating the start of this drive's raycast ray