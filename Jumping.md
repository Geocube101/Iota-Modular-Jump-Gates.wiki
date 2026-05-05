## Waypoint Types
This mod has three different types of waypoint destinations that can be used for jumping
* GPS Coordinates _(Untethered)_
* Beacons _(Untethered)_
* Other Jump Gates _(Tethered)_

### GPS Coordinates
GPS coordinates are an untethered waypoint type targeting a player's GPS marker in space.<br />
They require no specific configuration to jump to.

### Beacons
Beacons are an untethered waypoint type targeting a beacon.<br />
Jumping to a beacon will target a spherical area around the beacon - the jump will fail if there is insufficient space around the beacon for the entity being jumped.

Jumping to a beacon requires that the jump gate's construct has at least one working antenna that can "see" the beacon.<br />
In other words, the antenna will need to be within the beacon's broadcast radius.

### Jump Gates
Jump gates are a tethered waypoint type targeting another jump gate.<br />
Jumping to a jump gate will preserve all entity offsets and orientations - along with relative entity velocities.<br />
A jump will fail if an entity is occupying the specific space in the target gate already.

Jumping to a jump gate requires that both jump gates have a comm link, either through normal radio antennas or laser antennas.<br />
A gate cannot target another gate on the same construct.<br />
Whether a gate requires a comm link can be controlled in the configuration file - See [RequireGridCommLink](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#requiregridcommlink)

## Untethered vs Tethered Waypoints
GPS and beacons are both considered untethered, which means there can be some random error and they may not be fully accurate.<br />
Other jump gates are considered tethered. When the waypoint is another gate, there is no randomness or error applied to the destination.

## Cost of Untethered Jumps
### Random Offset
The farther an untethered jump is away from the sending gate, the higher that error may be.<br/>
For every kilometer of distance between the gate and its destination, the randomness increases by 10 meters for large grid gates and 50 meters for small grid gates.

_This setting can be changed. See [GateRandomOffsetPerKilometer](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#gaterandomoffsetperkilometer) in the config_

### Gravity Warping
Untethered jumps can also be affected by natural gravity sources such as planets.

For every unit of gravitational acceleration "g", the path is bent towards the gravity source by 5 kilometers for large grid gates and 10 kilometers for small grid gates.<br/>
This means that if the point being checked is under 0.5 g of gravity, that point will be offset towards the gravity source by 2.5 kilometers on large grid and 5 kilometers on small grid.

The path between the gate and its destination is broken up into segments a kilometer long and gravity is checked at every point.<br/>
As a result, jumping near planets can bend the path depending on the gravity.

_This setting can be changed. See [GateKilometerOffsetPerUnitG](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#gatekilometeroffsetperunitg) in the config_

## Wormholes
![Jump Gate Wormhole](https://github.com/Geocube101/Image-Database/blob/6a98de890d973bf02398e9f0439a2ddf47dc6889/SpaceEngineers/IMJG/2026-03-02-22-54-51-368.png)
Gates can be modified to create a wormhole instead of a single instant jump.<br />
Once active, ships and other entities can pass through from one end to another as long as the connection is maintained.<br />
To close the connection, the jump can be cancelled normally.<br />
By default, wormholes can stay open for at most 38 minutes. *See [MaxGateWormholeDurationSeconds](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#maxgatewormholedurationseconds) to change this limit*<br />
Server admins can bypass this limit by enabling `Bypass Wormhole Timelimit` in the jump gate controller or remote antenna.<br />

To prevent unwanted wormholes, the target gate must also be configured to use wormholes.<br />
If the target gate is not properly configured, the connection will fail.<br />

To switch a gate to use wormholes, enable the setting `Enable Wormhole Activation` in the jump gate controller or remote antenna.

*Wormholes can only be created between two gates.*<br />
