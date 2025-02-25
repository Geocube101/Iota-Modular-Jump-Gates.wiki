# The Jump Gate Controller Options
***
The controller has many terminal options allowing for customization of the attached jump gate.
This page lists all terminal options and their purpose.

### "Active Jump Gate"
This is a list showing which gates on the construct are available and which gate is currently controlled by this controller.
Each jump gate can have only one controller attached and each controller can only control one gate.

### "Jump Gate Name"
This option specifies the name of the attached jump gate. Names do not have to be unique and while they can be left blank, its better to name gates for organization purposes later.

### "Destination Waypoints"
This is a list of all destinations this gate can currently jump to. Destinations are grouped based on their type and at least one must be selected to activate the gate.
_Destinations are filtered and will not show if they exceed the distance limits allowed by config_
The various types of destinations are as follows:

* _Jump Gates:_ These are other jump gates that can be reached. By default, a jump gate is reachable if the grid its on can be accessed via antennas, though this can be changed in config. If the size of two gates is different, the smaller of the two will be used when considering what entities are "inside" the gate's jump space.
* _Beacons:_ These are any beacons visible to this construct's antennas. Unlike GPSs, beacons don't incur an untethered jump cost.
* _GPS:_ Each player can select a GPS from their own list of GPS coordinates for use by the gate. GPS coordinates incur an extra cost, as there is not another gate or beacon to tether the endpoint. As such, the farther a GPS is from the gate, the higher the error in distance. See "GateRandomOffsetPerKilometer" and UntetheredJumpEnergyCost" in the config for more information.
* _Server:_ This option is not currently enabled as there is no way to properly implement such functionality. See "" to petition for code allowing cross server communication.

### "Jump Gate Animation"
This is a list of all loaded animations used when the jump gate is jumping. An animation must be selected to activate the gate. Animations control the charge time, color and particles of the gate, see "" for making your own animations.

### "Allow Inbound Jumps" and "Allow Outbound Jumps"
Whether this gate should allow incoming or outgoing jumps respectively. A gate can be disabled by disabling both options.

### "Allowed Entities"
A list of all the entities currently within the jump space that may be jumped by this gate. Any entity not on this list cannot be jumped by this gate.

### "Minimum Mass (Kg):" and "Maximum Mass (Kg):"
This filter specifies the minimum and maximum masses (in kilograms) an entity must be to be considered for jump. Any entity outside this range will be blacklisted automatically by the jump gate.

### "Minimum Size:" and "Maximum Size:"
This filter specifies the minimum and maximum grid size (in blocks) a construct must be to be considered for jump. Any entity outside this range will be blacklisted automatically by the jump gate.