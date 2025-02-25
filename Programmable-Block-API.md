**This mod provides a series of variables and methods for interacting with this mod's blocks, jump gates, and constructs.**<br />
**All properties are for use on upgrade modules `IMyUpgradeModule` and will fail on any other block type**<br />
**For an example program, see ""**

# Cube Block Base Properties
_These properties are available on all upgrade modules and blocks of this mod_<br />
_Notice: Most of these properties, while available on all upgrade modules, will throw errors on blocks not from this mod_

### IOTA.ModularJumpGatesMod.BlockBase.IsDirty _(bool - get)_
* Gets whether this block is marked dirty
* Dirty blocks will be sent to clients on next tick
* Property cannot be set (use IOTA.ModularJumpGatesMod.BlockBase.SetDirty) to mark this block dirty

### IOTA.ModularJumpGatesMod.BlockBase.IsMarkedForClose _(bool - get)_
* Gets whether this block is marked for close
* Block will most likely be closed on next tick

### IOTA.ModularJumpGatesMod.BlockBase.IsClosed _(bool - get)_
* Gets whether this block is marked for close
* Block will most likely be closed on next tick

### IOTA.ModularJumpGatesMod.BlockBase.SetDirty _(Action - get)_
* Marks this block dirty
* Block will be synced with clients on next tick

### IOTA.ModularJumpGatesMod.BlockBase.BlockSettings _(Dictionary<string, object> - get/set)_
* Gets or sets the specified block's block settings
* Block settings represent a block's terminal settings
* Will fail if not a capacitor or controller

### IOTA.ModularJumpGatesMod.BlockBase.Configuration _(Dictionary<string, object> - get)_
* Gets the specified block's local configuration variables
* Will fail if not a capacitor or drive

### IOTA.ModularJumpGatesMod.BlockBase.DrainStoredCharge _(Func<double, double> - get)_
* Drains the specified amount of power (in megawatts) from the specified block's power buffer
* Returns the amount of power (in megawatts) remaining that could not be drained
* Will fail if not a capacitor or drive

### IOTA.ModularJumpGatesMod.BlockBase.StoredChargeMW _(double - get)_
* Gets the amount of power (in megawatts) currently stored in the specified block's power buffer
* Will fail if not a capacitor or drive

### IOTA.ModularJumpGatesMod.BlockBase.IsConstructDirty _(bool - get)_
* Gets whether this block's construct is marked dirty
* Dirty constructs will be sent to clients on next tick
* Property cannot be set (use IOTA.ModularJumpGatesMod.BlockBase.SetConstructDirty) to mark this construct dirty

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructMainGrid _(IMyCubeGrid - get)_
* Gets the primary cube grid associated with this block's construct

### IOTA.ModularJumpGatesMod.BlockBase.IsConstructValid _(bool - get)_
* Gets whether this block's construct is valid
* An invalid construct will likely be closed or remapped internally and should not be used further

### IOTA.ModularJumpGatesMod.BlockBase.IsConstructStatic _(bool - get)_
* Gets whether at least one block in this construct is a station

### IOTA.ModularJumpGatesMod.BlockBase.ConstructHasCommLink _(bool - get)_
* Gets whether this block's construct has at least one working laser or radio antenna

### IOTA.ModularJumpGatesMod.BlockBase.ConstructHasOneUpdate _(bool - get)_
* Gets whether this block's construct has been updated by this mod at least once
* Most variables on the construct may fail or not work properly if this is false

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructMass _(double - get)_
* Gets the total sum of all grids' masses on this construct

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCenterOfVolume _(Vector3D - get)_
* Gets the averaged center of volume of all grids on this construct

### IOTA.ModularJumpGatesMod.BlockBase.GetConstructCenterOfMass _(Vector3D - get)_
* Gets the averaged center of mass of all grids on this construct