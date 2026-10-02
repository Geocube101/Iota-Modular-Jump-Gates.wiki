This mod has two configuration files:

- A local world configuration to apply to each world
- A global configuration to apply to all worlds

The local configuration file can be found in the world's local storage folder - (`LocalModConfigurationV1.xml`)<br />
The global configuration file can be found in the mod's storage folder - (`3313236685.sbm_IotaModularJumpGatesLogic/GlobalModConfigurationV1.xml`)<br />
Any values supplied in the global configuration will override their respective local configuration values.<br />
This page covers each of the options and what they do.<br />
Most of the block specific options have an entry for both large and small grid variants. Those will be merged here for simplicity.

# Capacitor Configuration
***
### MaxCapacitorChargeMW
The maximum possible charge this capacitor can hold in megawatts.

_Default:_ 1000 Large, 200 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [1,INF)

### MaxCapacitorChargeRateMW
The maximum possible rate of charge of this capacitor in megawatts per second.

_Default:_ 12.5 Large, 2.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### CapacitorChargeEfficiency
The power transfer efficiency of capacitors when charging.

_Default:_ 0.95 Large, 0.8 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]

### CapacitorDischargeEfficiency
The power transfer efficiency of capacitors when discharging.

_Default:_ 0.75 Large, 0.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]

### CapacitorRateCapacityCoefficent
The value 'a' in the capacitor charge rate equation 'R=r*(1-a*x^b))' where:<br />
* R is the final charge rate<br />
* r = MaxCapacitorChargeRateMW<br />
* a = CapacitorRateCapacityCoefficent<br />
* b = CapacitorRateCapacityExponent<br />
* x = The current charge percentage

_Default:_ 1 Large, 1 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### CapacitorRateCapacityExponent
The value 'b' in the capacitor charge rate equation 'R=r*(1-a*x^b))' where:<br />
* R is the final charge rate<br />
* r = MaxCapacitorChargeRateMW<br />
* a = CapacitorRateCapacityCoefficent<br />
* b = CapacitorRateCapacityExponent<br />
* x = The current charge percentage

_Default:_ 1 Large, 1 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

# Drive Configuration
***
### DriveRaycastDistance
The maximum distance (in meters) a drive can raycast to check gate intersections.

_Default:_ 250 Large, 50 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0, INF)

### DriveRaycastWidth
The maximum offset (in meters) in which drive raycast rays are considered to be overlapping.

_Default:_ 2.5 Large, 0.5 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0, INF)

### MaxDriveChargeMW
The maximum possible charge this drive can hold in megawatts.

_Default:_ 100 Large, 25 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [1,INF)

### MaxDriveChargeRateMW
The maximum possible rate of charge of this drive in megawatts per second.

_Default:_ 10 Large, 2 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### DriveIdleInputWattageMW
The base power draw of drives in megawatts when idle.

This is the value used when this drive is not part of a jump gate or this drive's jump gate is not outbound.

_Default:_ 50 Large, 15 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (0,INF)

### DriveActiveInputWattageMW
The base power draw of drives in megawatts when active.

This is the value used when this drive's jump gate is outbound.

_Default:_ 75 Large, 45 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (0,INF)

### DriveChargeEfficiency
The power transfer efficiency of drives when charging.

_Default:_ 0.99 Large, 0.95 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]

# Jump Gate Configuration
***
### MinimumJumpDistance
The minimum distance (in meters) below which a destination cannot be jumped to by a gate.<br />
Should not be larger than MaximumJumpDistance.

_Default:_ 5000 Large, 2500 Small<br />
_Can Be NaN/INF:_ False/True<br />
_Range:_ [0,INF]

### MaximumJumpDistance
The maximum distance (in meters) above which a destination cannot be jumped to by a gate.<br />
Should not be smaller than MinimumJumpDistance.

_Default:_ +INF Large, +INF Small<br />
_Can Be NaN/INF:_ False/True<br />
_Range:_ [0,INF]

### UntetheredJumpEnergyCost 
The factor by which to multiply the calculated power usage for untethered jumps.<br />
GPS coordinates and beacons are considered untethered.

_Default:_ 1.05 Large, 1.10 Small<br />
_Can Be NaN/INF:_ False/True<br />
_Range:_ [0,INF]

### GateDistanceScaleExponent
The exponent directly responsible for calculating the ratio between distance and gate size.<br />
This value is calculated using "MaxJumpGate50Distance" and setting it manually has no effect.<br />
For calculating maximum distance given gate size: `DISTANCE = ((JUMP_GATE_SIZE ^ GATE_SCALE_EXPONENT) * 1000) + MINIMUM_JUMP_DISTANCE`<br />
For calculating gate size given maximum distance: `JUMP_GATE_SIZE = CEIL(((DISTANCE - MINIMUM_JUMP_DISTANCE) / 1000) ^ (1 / GATE_SCALE_EXPONENT))`

### MaxJumpGate50Distance 
The maximum jump gate reachable distance (in meters) for a 50 drive jump gate<br />
This is used as a baseline for calculating all other jump gates' values<br />
This value is the "Max Reasonable Distance" for a jump gate with 50 drives.<br />
A gate's reasonable distance is the maximum distance a jump gate can jump such that it's power factor doesn't exceed 1

_Default:_ 1,000,000,000 Large, 50,000,000 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### GatePowerFactorExponent 
The exponent 'b' used for power factor calculations: `(a * x - a) ^ b + 1`<br />
Where:<br />
* a = The gate's power falloff factor<br />
* x = The gate's distance ratio<br />
* b = This value (1 is linear)<br />
Specifies how quickly the power factor changes given how close a large grid gate is to its reasonable distance<br />
Should not be less than 1 (though it is possible, the math may get weird)

_Default:_ 3 Large, 3 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### GatePowerFalloffFactor
The value 'a' used for power factor calculations on jump gates: `(a * x - a) ^ b + 1`<br />
Where:<br />
* a = This value<br />
* x = The gate's distance ratio<br />
* b = The gate's power factor exponent (1 is linear)<br />
Specifies the narrowness of the curve, higher values result in a narrower curve<br />
Negative values flip power curve - closer distances cost more

_Default:_ 1 Large, 1 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (-INF,INF)

### GateKilowattPerKilogram
The power (in kilowatts) required gate to jump one kilogram of mass

_Default:_ 0.025 Large, 0.075 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### GateRandomOffsetPerKilometer
The maximum distance (in kilometers) per kilometer of travel an endpoint can be offset by if untethered<br />
Example: Jumping 100 kilometers with this value at 0.01 means a random offset of 1 kilometer from the endpoint

_Default:_ 0.001 Large, 0.005 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### GateKilometerOffsetPerUnitG
The maximum distance (in kilometers) per unit of gravity 'g' an endpoint will be offset by if untethered<br />
Example: Jumping to 5g gravity with this value at 1 will offset the destination 5 kilometers toward the gravity source if untethered

_Default:_ 0.5 Large, 0.825 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (-INF,INF)

### IgnoreDockedGrids
If false, grids docked to the jump gate inside it's jump space will have constraints (landing gear, connectors, etc...) destroyed during jump<br />
If true, grids docked will be ignored

_Default:_ false<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### ChargingDriveEffectorForceN 
The force (in Newtons) applied to every drive in a jump gate away from the jump node when the gate is charging.

_Default:_ 1000 Large, 250 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ (-INF,INF)

### MaxConcurrentJumps
The maximum number of total jumps that are allowed at a time.<br />
Useful for servers trying to limit their CPU usage.<br />
Set to 0 for infinite concurrent jumps.

_Default:_ 50 if server, 0 otherwise<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ [0,4294967295]

### ConfineUntetheredSpread
Whether ships jumping to an untethered destination have randomness applied to each ship or once per the entire fleet.

_Default:_ false<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### GateRandomDisplacementRadius
The radius (in meters) in which a jump gate can randomly displace its jumped entities when untethered<br />
Unlike "GateRandomOffsetPerKilometer", this value is not distance dependent

_Default_: 0 Large, 0 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### MinimumControlOwnerFactionRatio
The minimum percentage of a jump gate's drives that must be owned by the controller owner's faction to allow binding<br />
If the owner of a controller or jump gate owns less than this percent of jump gate drives for a jump gate, that jump gate cannot be connected to

_Default_: 0.25<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]

### MaximumGravitySegmentCount
The maximum number of segments a jump path can be broken into when calculating gravity lensing<br />
The more paths, the longer the computation will take but the higher the lensing resolution<br />
The minimum segment length is hardcoded at 1 Km so the mod will use the lesser number between this value and (path_length / 1000 m)

_Default_: 100000<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,4294967295]

## Gate Explosion Settings

### EnableGateExplosions
Whether gates can explode<br />
Must be enabled to show detonation terminal controls

_Default_: false<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### GateExplosionDamageMultiplier
A modifier for gate explosions<br />
Damage and range are multiplied by this value

_Default_: 1 Large, 1 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### GateExplosionDamagePercent
The percentage of gate drives that must be disabled before the gate detonates

_Default_: 0.75 Large, 0.75 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,1]

## Gate Wormhole Settings

### GateWormholePowerMultiplier
The power multiplier a large grid jump gate applies when opening a sustained wormhole

_Default:_ 1.5 Large, 2 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF)

### AllowGateWormholeActivation
Whether to allow jump gates to be activated as wormholes for sustained jumps

_Default_: true<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### MaxGateWormholeDurationSeconds
The maximum amount of time a large grid jump gate can remain open as a wormhole for sustained jumps, in seconds

_Default:_ 2280 Large, 2280 Small<br />
_Can Be NaN/INF:_ False/False<br />
_Range:_ [0,INF]

## Gate Waypoint Settings

### AllowGateGPSWaypoints
Whether a jump gate can target GPS waypoints<br />
If disabled, GPS waypoints cannot be selected and any currently selected GPS waypoint will be deselected automatically

_Default:_ True Large, True Small<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### AllowGateBeaconWaypoints
Whether a jump gate can target beacon waypoints<br />
If disabled, beacon waypoints cannot be selected and any currently selected beacon waypoint will be deselected automatically

_Default:_ True Large, True Small<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### AllowGateJumpGateWaypoints
Whether a jump gate can target jump gate waypoints<br />
If disabled, jump gate waypoints cannot be selected and any currently selected jump gate waypoint will be deselected automatically

_Default:_ True Large, True Small<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### AllowGateServerWaypoints
Whether a jump gate can target server antenna waypoints<br />
If disabled, server antenna waypoints cannot be selected and any currently selected server antenna waypoint will be deselected automatically<br />
_Server antennas are not implemented; changing this value has no effect_

_Default:_ True Large, True Small<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

# Construct Configuration
***
### RequireGridCommLink
If true, gates can only see other gates connected via antennas or part of the same construct.

_Default:_ true<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### MaxTotalGatesPerConstruct 
The maximum number of jump gates a single construct can have.< br />
Useful for servers trying to limit their CPU usage.<br />
Set to 0 for infinite gates per construct.

_Default:_ 3 if server, 0 otherwise<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ [0,4294967295]

### MaxLargeGatesPerConstruct 
The maximum number of large grid jump gates a single construct can have.< br />
Useful for servers trying to limit their CPU usage.<br />
Set to 0 for infinite gates per construct.

_Default:_ 3 if server, 0 otherwise<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ [0,4294967295]

### MaxSmallGatesPerConstruct 
The maximum number of small grid jump gates a single construct can have.< br />
Useful for servers trying to limit their CPU usage.<br />
Set to 0 for infinite gates per construct.

_Default:_ 3 if server, 0 otherwise<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ [0,4294967295]

# General Configuration
***
### DebugLogVerbosity 
Sets the verbosity level of debug information in the log file.

_Default:_ 5<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ [0,5]

### DrawSyncDistance 
The maximum distance (in meters) in which clients will be shown debug draw and gate particles.

_Default:_ 5000<br />
_Can Be NaN/INF:_ False/True<br />
_Range:_ [500,INF]

### LenientJumps 
If false, grids partially outside the jump space will be sheared.<br />
When false, a warning will appear indicating if a grid is partially outside the jump space. At the conclusion of the charging animation, all marked blocks will be destroyed, the grid split, and the part within the jump space will be jumped.

_Default:_ true<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### HighlightShearBlocks 
If true, highlights blocks that will be sheared by the jump space.

_Default:_ true<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### SafeJumps 
If false, untethered jumps will have randomness applied to endpoint.<br />
SEE: [GeneralConfiguration/RandomOffsetPerKilometer](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#gaterandomoffsetperkilometer)

_Default:_ false<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### ConcurrentGridUpdateThreads 
The number of concurrent threads to use for construct updates<br />

_Default:_ 8 if server, 3 otherwise<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ [0,255]

### SyphonReactorPower 
If true, allows jump gates to pull power directly from the reactor if instantaneous power is insufficient.

_Default:_ true<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### ShowHiddenGPSMarkers
If true, hidden/disabled GPS markers will be shown as a destination on the jump gate controller/antenna.<br />
This will default to true if Real Solar Systems mod is enabled.

_Default:_ false<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA

### MaxStoredModSpecificLogFiles
*This value is only visible in the global configuration*<br />
The maximum number of mod-specific log files stored before the mod automatically deletes extras.<br />

_Default:_ 25<br />
_Can Be NaN/INF:_ False<br />
_Range:_ [0,4294967295]

### AllowAdminWormholeDurationBypass
Whether to allow admins to bypass the wormhole maximum duration

_Default:_ true<br />
_Can Be NaN/INF:_ NA<br />
_Range:_ NA