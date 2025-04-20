**This mod provides a series of variables and methods for interacting with this mod's blocks, jump gates, and constructs.**<br />
**All properties listed here are for use on upgrade modules `IMyUpgradeModule` and will fail on any other block type**<br />
**For an example program, see ""**

# Cube Block Base Properties
_These properties are available on all upgrade modules and blocks of this mod_<br />
_Notice: Most of these properties, while available on all upgrade modules, will throw errors on blocks not from this mod_

### IOTA.ModularJumpGatesMod.BlockBase.IsDirty _(`bool` - get)_
* Gets whether this block is marked dirty
* Dirty blocks will be sent to clients on next tick
* Property cannot be set (use IOTA.ModularJumpGatesMod.BlockBase.SetDirty) to mark this block dirty

### IOTA.ModularJumpGatesMod.BlockBase.FullyInitialized _(`bool` - get)_
* Gets whether this mod's session and constructs are fully initialized
* This is true after all initial constructs have been ticked at least once

### IOTA.ModularJumpGatesMod.BlockBase.IsMarkedForClose _(`bool` - get)_
* Gets whether this block is marked for close
* Block will most likely be closed on next tick

### IOTA.ModularJumpGatesMod.BlockBase.IsClosed _(`bool` - get)_
* Gets whether this block is marked for close
* Block will most likely be closed on next tick

### IOTA.ModularJumpGatesMod.BlockBase.SetDirty _(`Action` - get)_
* Marks this block dirty
* Block will be synced with clients on next tick

### IOTA.ModularJumpGatesMod.BlockBase.BlockSettings _(`Dictionary<string, object>` - get/set)_
* Gets or sets the specified block's block settings
* Block settings represent a block's terminal settings
* Will fail if not a capacitor or controller

### IOTA.ModularJumpGatesMod.BlockBase.Configuration _(`Dictionary<string, object>` - get)_
* Gets the specified block's local configuration variables
* Will fail if not a capacitor or drive

### IOTA.ModularJumpGatesMod.BlockBase.DrainStoredCharge _(`Func<double, double>` - get)_
* Drains the specified amount of power (in megawatts) from the specified block's power buffer
* Returns the amount of power (in megawatts) remaining that could not be drained
* Will fail if not a capacitor or drive
* Parameters: power_to_drain

### IOTA.ModularJumpGatesMod.BlockBase.StoredChargeMW _(`double` - get)_
* Gets the amount of power (in megawatts) currently stored in the specified block's power buffer
* Will fail if not a capacitor or drive

### IOTA.ModularJumpGatesMod.BlockBase.IsConstructDirty _(`bool` - get)_
* Gets whether this block's construct is marked dirty
* Dirty constructs will be sent to clients on next tick
* Property cannot be set (use [`IOTA.ModularJumpGatesMod.BlockBase.SetConstructDirty`](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/PB-API-(Cube-Block-Base)#iotamodularjumpgatesmodblockbasesetconstructdirty-action---get)) to mark this construct dirty

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructMainGrid _(`IMyCubeGrid` - get)_
* Gets the primary cube grid associated with this block's construct

### IOTA.ModularJumpGatesMod.BlockBase.IsConstructValid _(`bool` - get)_
* Gets whether this block's construct is valid
* An invalid construct will likely be closed or remapped internally and should not be used further

### IOTA.ModularJumpGatesMod.BlockBase.IsConstructStatic _(`bool` - get)_
* Gets whether at least one block in this construct is a station

### IOTA.ModularJumpGatesMod.BlockBase.ConstructHasCommLink _(`bool` - get)_
* Gets whether this block's construct has at least one working laser or radio antenna

### IOTA.ModularJumpGatesMod.BlockBase.ConstructHasOneUpdate _(`bool` - get)_
* Gets whether this block's construct has been updated by this mod at least once
* Most variables on the construct may fail or not work properly if this is false

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructMass _(`double` - get)_
* Gets the total sum of all grids' masses on this construct

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCenterOfVolume _(`Vector3D` - get)_
* Gets the averaged center of volume of all grids on this construct

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCenterOfMass _(`Vector3D` - get)_
* Gets the averaged center of mass of all grids on this construct

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFullyInitialized_(`bool` - get)_
* Gets whether this construct has completed it's initial tick

### IOTA.ModularJumpGatesMod.BlockBase.MarkConstructGatesForUpdate _(`Action` - get)_
* Marks gates in this block's construct for rebuild
* Construct will recalculate drive intersections, rebuild gates, and update gate colliders on next tick

### IOTA.ModularJumpGatesMod.BlockBase.SetConstructDirty _(`Action` - get)_
* Marks this block's construct as dirty
* Construct will be synced with clients on next tick

### IOTA.ModularJumpGatesMod.BlockBase.SetConstructStaticness _(`Action<bool>` - get)_
* Sets whether all grids on this block's construct should be static
* Parameters: staticness

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructControllers _(`Action<List<IMyUpgradeModule>, Func<IMyUpgradeModule, bool>>` - get)_
* Gets all jump gate controllers attached to this construct
* Parameters: `controllers`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructDrives _(`Action<List<IMyUpgradeModule>, Func<IMyUpgradeModule, bool>>` - get)_
* Gets all jump gate drives attached to this construct
* Parameters: `drives`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetUnassociatedConstructDrives _(`Action<List<IMyUpgradeModule>, Func<IMyUpgradeModule, bool>>` - get)_
* Gets all jump gate drives attached to this construct that aren't bound to a jump gate
* Parameters: `drives`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCapacitors _(`Action<List<IMyUpgradeModule>, Func<IMyUpgradeModule, bool>>` - get)_
* Gets all jump gate capacitors attached to this construct
* Parameters: `capacitors`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructLaserAntennas _(`Action<List<IMyLaserAntenna>, Func<IMyLaserAntenna, bool>>` - get)_
* Gets all jump gate laser antennas attached to this construct
* Parameters: `antennas`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructRadioAntennas _(`Action<List<IMyRadioAntenna>, Func<IMyRadioAntenna, bool>>` - get)_
* Gets all jump gate radio antennas attached to this construct
* Parameters: `antennas`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructBeacons _(`Action<List<IMyBeacon>, Func<IMyBeacon, bool>>` - get)_
* Gets all jump gate beacons attached to this construct
* Parameters: `beacons`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructJumpGates _(`Action<List<long>, Func<long, bool>>` - get)_
* Gets all jump gates attached to this construct
* Parameters: `jump_gate_ids`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCubeGrids _(`Action<List<IMyCubeGrid>, Func<IMyCubeGrid, bool>>` - get)_
* Gets all cube grids attached to this construct
* Parameters: `beacons`, `filter`

### IOTA.ModularJumpGatesMod.BlockBase.DoesConstructHaveGrid _(`Func<IMyCubeGrid, bool>` - get)_
* Checks if the specified grid is a subgrid of this block's construct
* Parameters: `grid`

### IOTA.ModularJumpGatesMod.BlockBase.IsGridCommLinkedWithConstruct _(`Func<IMyCubeGrid, bool, bool>` - get)_
* Checks if the specified grid is reachable from this block's construct using antennas
* Parameters: `grid`, `update_listing`

### IOTA.ModularJumpGatesMod.BlockBase.IsBeaconWithinConstructReverseBroadcastSphere _(`Func<IMyBeacon, bool, bool>` - get)_
* Checks if the specified beacon can be seen from any antenna on this block's construct
* Parameters: `beacon`, `update_listing`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructControllerCount _(`Func<Func<IMyUpgradeModule, bool>, int>` - get)_
* Returns the number of controllers on this block's construct matching the specified predicate or the number of all controllers if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructDriveCount _(`Func<Func<IMyUpgradeModule, bool>, int>` - get)_
* Returns the number of drives on this block's construct matching the specified predicate or the number of all drives if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCapacitorCount _(`Func<Func<IMyUpgradeModule, bool>, int>` - get)_
* Returns the number of capacitors on this block's construct matching the specified predicate or the number of all capacitors if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructLaserAntennaCount _(`Func<Func<IMyLaserAntenna, bool>, int>` - get)_
* Returns the number of laser antennas on this block's construct matching the specified predicate or the number of all laser antennas if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructRadioAntennaCount _(`Func<Func<IMyRadioAntenna, bool>, int>` - get)_
* Returns the number of radio antennas on this block's construct matching the specified predicate or the number of all radio antennas if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructBeaconCount _(`Func<Func<IMyBeacon, bool>, int>` - get)_
* Returns the number of beacons on this block's construct matching the specified predicate or the number of all beacons if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCubeGridCount _(`Func<Func<IMyCubeGrid, bool>, int>` - get)_
* Returns the number of grids attached to this block's construct matching the specified predicate or the number of all grids if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructJumpGateCount _(`Func<Func<long, bool>, int>` - get)_
* Returns the number of gates on this block's construct matching the specified predicate or the number of all gates if the predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructBlockCount _(`Func<Func<IMySlimBlock, bool>, int>` - get)_
* Returns the number of blocks attached this block's construct matching the specified predicate or the number of all blocks if the predicate is null
* This includes armor blocks
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.SyphonConstructCapacitorPower _(`Func<double, double>` - get)_
* Syphons power from capacitors attached to this block's construct
* Returns the remaining power (in megawatts) after syphon
* Parameters: `power_to_syphon_mw`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructLaserAntenna _(`Func<long, IMyLaserAntenna>` - get)_
* Gets an attached laser antenna by ID
* Parameters: `block_id`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstLaserAntenna _(`Func<Func<IMyLaserAntenna, bool>, IMyLaserAntenna>` - get)_
* Gets the first attached laser antenna to match the specified predicate or the attached first laser antenna if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructRadioAntenna _(`Func<long, IMyRadioAntenna>` - get)_
* Gets an attached radio antenna by ID
* Parameters: `block_id`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstRadioAntenna _(`Func<Func<IMyRadioAntenna, bool>, IMyRadioAntenna>` - get)_
* Gets the first attached radio antenna to match the specified predicate or the first attached radio antenna if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructBeacon _(`Func<long, IMyBeacon>` - get)_
* Gets an attached beaconna by ID
* Parameters: `block_id`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstBeacon _(`Func<Func<IMyBeacon, bool>, IMyBeacon>` - get)_
* Gets the first attached beacon to match the specified predicate or the first attached beacon if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstJumpGate _(`Func<Func<long, bool>, long>` - get)_
* Gets the first attached jump gate ID to match the specified predicate or the first attached jump gate ID if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCapacitor _(`Func<long, IMyUpgradeModule>` - get)_
* Gets an attached capacitor by ID
* Parameters: `block_id`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstCapacitor _(`Func<Func<IMyUpgradeModule, bool>, IMyUpgradeModule>` - get)_
* Gets the first attached capacitor to match the specified predicate or the first attached capacitor if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructDrive _(`Func<long, IMyUpgradeModule>` - get)_
* Gets an attached jump gate drive by ID
* Parameters: `block_id`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstDrive _(`Func<Func<IMyUpgradeModule, bool>, IMyUpgradeModule>` - get)_
* Gets the first attached jump gate drive to match the specified predicate or the first attached jump gate drive if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructController _(`Func<long, IMyUpgradeModule>` - get)_
* Gets an attached jump gate controller by ID
* Parameters: `block_id`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstController _(`Func<Func<IMyUpgradeModule, bool>, IMyUpgradeModule>` - get)_
* Gets the first attached jump gate controller to match the specified predicate or the first attached jump gate controller if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCubeGrid _(`Func<long, IMyCubeGrid>` - get)_
* Gets an attached grid by ID
* Parameters: `grid_id`

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructFirstCubeGrid _(`Func<Func<IMyCubeGrid, bool>, IMyCubeGrid>` - get)_
* Gets the first attached grid to match the specified predicate or the first attached grid if predicate is null
* Parameters: `predicate`

### IOTA.ModularJumpGatesMod.BlockBase.CalculateConstructGateTotalAvailableInstantPower _(`Func<long, double>` - get)_
* Calculates the total instant power (in megawatts) available for the specified jump gate
* The instant power available is the sum of the stored charges of all working capacitors and all working drives attached to the specified gate
* Parameters: `gate_id`

### IOTA.ModularJumpGatesMod.BlockBase.CalculateConstructGateTotalPossibleInstantPower _(`Func<long, double>` - get)_
* Calculates the total instant power (in megawatts) possible for the specified jump gate
* The instant power available is the sum of the stored charges of all capacitors and all drives attached to the specified gate whether working or not
* Parameters: `gate_id`

### IOTA.ModularJumpGatesMod.BlockBase.CalculateConstructGateTotalMaxPossibleInstantPower _(`Func<long, double>` - get)_
* Calculates the max total instant power (in megawatts) possible for the specified jump gate
* The instant power available is the sum of the stored charges of all capacitors and all drives attached to the specified gate whether working or not
* Unlike the previous method, this method ignores certain block specific settings (like whether a capacitor is set to recharge or discharge)
* Parameters: `gate_id`