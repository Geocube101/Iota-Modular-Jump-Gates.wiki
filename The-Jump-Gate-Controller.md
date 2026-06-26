![A Jump Gate Controller](https://github.com/Geocube101/Image-Database/blob/98210cfdef4f4b34194745d6351207cff9f65dd2/SpaceEngineers/IMJG/2025-07-10-17-51-34-404.png)

# Setup
Jump gate controllers are the primary method to control a jump gate.<br />
Controllers must be on the same grid as a jump gate, unless connecting through a remote antenna.<br />
Each controller can control exactly one gate and each gate can be controlled by one controller (or antenna).<br />
Only jump gates not controlled by another controller or antenna can be selected for control.<br />
Once a gate is selected, the projection of the gate should appear above the controller.<br />

# Holo-Display
### Messages
* "Jump Gate Offline": This message displays when a gate is connected but the gate's drives are powered off or disabled
* "No Antenna Connection": This message displays when a controller is connected to an antenna, but the antenna has no connection to a remote jump gate
* "No Jump Gate Connected": This message displays when a valid jump gate was not selected in the controller terminal

### Jump-Gate Display
Upon connection, the controller will display a 3D wireframe image of the connected jump gate.<br />
The ellipsoid displays the gate's jump space, where objects need to be placed for the gate to jump them.<br />
Around the ellipsoid are a series of boxes indicating the individual jump gate drives. The color of those boxes indicate the following:
* Cyan: Drive is normal
* Red: Drive is disabled
* Orange: Drive is not owned

*If the number of drives owned by the owner of the controller is less than 25% (configurable) of the gate's drive count, the controller cannot control the attached jump gate*

# Standard Controller Setup Controls
### "Active Jump Gate"
This is a list showing which gates on the construct are available and which gate is currently controlled by this controller.<br />
Each jump gate can have only one controller attached and each controller can only control one gate.

### "Jump Gate Name"
This option specifies the name of the attached jump gate.<br />
Names do not have to be unique and while they can be left blank, its better to name gates for organization purposes later.

### "Terminal Section"
This option controls which terminal controls are currently displayed.<br />
Each option shows a different set of jump gate controls.

# Standard Gate Controls
### "Destination Waypoints"
This is a list of all destinations this gate can currently jump to.<br />
Destinations are grouped based on their type and at least one must be selected to activate the gate.<br />
_Destinations are filtered and will not show if they exceed the distance limits allowed by config_<br />
The various types of destinations are as follows:

* _Jump Gates:_ These are other jump gates that can be reached. By default, a jump gate is reachable if the grid its on can be accessed via antennas, though this can be changed in config. If the size of two gates is different, the smaller of the two will be used when considering what entities are "inside" the gate's jump space.
* _Beacons:_ These are any beacons visible to this construct's antennas. Unlike GPSs, beacons don't incur an untethered jump cost.
* _GPS:_ Each player can select a GPS from their own list of GPS coordinates for use by the gate. GPS coordinates incur an extra cost, as there is not another gate or beacon to tether the endpoint. As such, the farther a GPS is from the gate, the higher the error in distance. See "[GateRandomOffsetPerKilometer](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#gaterandomoffsetperkilometer)" and [UntetheredJumpEnergyCost](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#untetheredjumpenergycost)" in the config for more information.
* _Server:_ This option is not currently enabled as there is no way to properly implement such functionality. See "" to petition for code allowing cross server communication.

### "Jump Gate Animation"
This is a list of all loaded animations used when the jump gate is jumping.<br />
An animation must be selected to activate the gate.<br />
Animations control the charge time, color and particles of the gate, see "[AnimationsAPI](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Animations-API)" for making your own animations.

### "Allow Inbound Jumps" and "Allow Outbound Jumps"
Whether this gate should allow incoming or outgoing jumps respectively. A gate can be disabled by disabling both options.

### "Allow Owned Faction", "Allow Friendly Faction", "Allow Neutral Faction", "Allow Enemy Faction", "Allow Unowned Faction"
These options control what factions may jump to this gate.<br />
These filter based on faction relation not individual faction.

# Entity Filter Controls
### "Allowed Entities"
A list of all the entities currently within the jump space that may be jumped by this gate.<br />
Any entity not on this list cannot be jumped by this gate.

### "Minimum Mass (Kg):" and "Maximum Mass (Kg):"
This filter specifies the minimum and maximum masses (in kilograms) an entity must be to be considered for jump.<br />
Any entity outside this range will be blacklisted automatically by the jump gate.

### "Minimum Size:" and "Maximum Size:"
This filter specifies the minimum and maximum grid size (in blocks) a construct must be to be considered for jump.<br />
Any entity outside this range will be blacklisted automatically by the jump gate.

# Auto-Activation Controls
### "Enable Auto Activation"
Whether this gate can automatically activate.<br />
Gates will auto-activate if their activation conditions are met and at least one entity is within the jump space.<br />
Alternatively, a gate will cancel its auto-activation if these conditions are not met.

### "Minimum Mass (Kg):" and "Maximum Mass (Kg):"
This filter specifies the minimum and maximum masses (in kilograms) required in the jump space for the gate to activate.

### "Minimum Power (MW):" and "Maximum Power (MW):"
This filter specifies the minimum and maximum power (in megawatts) the gate must be between to activate the gate.<br />
Power is calculated based on the total mass within the jump space, the working drives attached to this gate, and the distance to the destination.

### "Activation Delay (s)"
The time (in seconds) after the auto-activation conditions are met to activate the gate.<br />
The maximum possible wait time is 1 minute.

# Extra Jump Gate Controls
### "Jump Space Radius:"
This specifies the radius of the jump space in meters.<br />
The jump space is automatically capped to be no further than the closest drive to the jump space center.

### "Jump Space Depth Percent:"
This controls the height of the jump space ellipsoid relative to its with.<br />
100% would be a perfect sphere and 50% would be halfway between a sphere and a flat disc.

### "Jump Space Fit Type:"
This controls how the maximum allowed jump space radius will be calculated.<br />
For less uniform shapes or longer shapes, try "Outer" to cover more of the gate's frame.
* Inner - This sets the radius to be the distance between the jump space center and the closest drive
* Outer - This sets the radius to be the distance between the jump space center and the farthest drive
* Average - This sets the radius to be the average distance between the jump space center and all drives

### "Gravity Alignment Type:"
This controls how entities will be aligned to the gravity at their destinations.<br />
For grids, "down" is calculated using either the main cockpit if set, or from all cockpits, doors, and wheels if unset.
* None - (The default) Entities will not be aligned to gravity and will follow normal alignment procedure
* Natural - Entities will be aligned to natural gravity
* Artificial - Entities will be aligned to artificial gravity
* Both - Entities will be aligned to the combined natural + artificial gravity vector

### "Effect Color Shift"
This adds the selected color on top of the selected animation's color when playing.<br />
Set to white to show the default animation's colors

### "Override Jump Gate Normal Vector"
Whether to override the jump gate's primary plane normal.<br />
This value controls how animations are oriented when the gate is active.<br />
By default, animations will point toward the endpoint.<br />
To see the normal and allow for proper placement, enable debug mode and look for the purple line drawn from the jump space.<br />
The three controls "X", "Y", and "Z", control the rotation of the normal vector in degrees.

### "Override Entity Orientation"
Whether to override jumped entities' final orientation.<br />
Normally, the gate will automatically orient an entity based on relative rotation to the gate, relative rotations between gates, and local gravity.<br />
The three controls "Pitch", "Yaw", and "Roll", control the final rotation of any jumped entity in degrees.<br />
If "Bypass Default Orientation" is enabled, the gate will skip all automatic orientations (including gravity and relative rotations) and instead apply the specified yaw, pitch, and roll by itself.<br />
If "Bypass Default Orientation" is disabled, the gate will apply the computed rotations, then apply the specified yaw, pitch, and roll on top of the resulting rotation.

# Debug Controls
### "Debug Mode"
Whether to enable the debug draw. This option is client only.
Debug mode enables the debug draw lines for drive intersections, jump space ellipses, drive raycast lines, the jump node, the gate normal, and true endpoint markers.<br />
It also unlocks the remaining options in this section.

### "Convert to Station"
Converts every grid on this construct to a station.<br />
This is useful only for constructs with a large number of subgrids where converting them manually would be too time consuming.<br />
A grid will only be converted to station if it's angular and linear velocities are zero.<br />
To see the number of subgrids that are stations, look at the jump gate controller's detailed info.

### "Convert to Ship"
Converts every grid on this construct to a ship.<br />
This is useful only for constructs with a large number of subgrids where converting them manually would be too time consuming.<br />
To see the number of subgrids that are ships, look at the jump gate controller's detailed info.

### "Rescan Entities"
This forcefully tells the attached jump gate to rebuild its physical detector.<br />
This will re-get all entities within the jump space.<br />
If an issue arises where entities are not showing up inside the jump space, try this option.

### "Reconstruct Gates"
This forcefully tells the attached construct to recalculate all drive intersections, rebuild jump gates, and reset jump gate colliders.<br />
If an issue arises where entities are not showing up inside the jump space or a gate shows as invalid when the drives do intersect, try this option.

### "Force Grids Update"
This forcefully tells the current client to download all stored constructs and jump gates from the server.
<br />This option is only available to non-server multiplayer clients.

### "Jump To Void"
This will activate the jump gate with a void destination.<br />
Any object within the jump space at the time of jump will be destroyed.<br />
No recovery is possible from this jump, but it can be interrupted as normal.<br />
This functionality is solely for the purpose of other mods using prefabs or NPC grids.

### "Jump From Void"
This will activate the jump gate with a void source.<br />
This jump will fail if any object is present within the jump space.<br />
This will spawn in a respawn pod at the center of the jump space.<br />
This functionality is solely for the purpose of other mods using prefabs or NPC grids.