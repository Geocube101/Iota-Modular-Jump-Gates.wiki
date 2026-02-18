![A Jump Gate Remote Antenna](https://github.com/Geocube101/Image-Database/blob/98210cfdef4f4b34194745d6351207cff9f65dd2/SpaceEngineers/IMJG/2025-07-10-17-54-33-661.png)

# Setup
Jump gate antennas allow external grids to control a jump gate. This is suitable for public gates where an operator cannot be present at all times.<br />
Each antenna has three channels allowing remote control of three separate jump gates.<br />
*The antenna only allows for remote connections. Ships trying to connect remotely to a gate still need a jump gate controller*

### Jump Gate
Setup requires at least two antennas, one on the jump gate's grid, and another on the ship requesting remote control.<br />
Inside the jump gate antenna's control panel, select the channel and jump gate.<br />
The remaining options are similar to the jump gate controller and act as default values.<br />
The antenna also has a section that controls what values a remote controller can change.<br />
*Jump gates do not need both an antenna and a controller as only one will be allowed to control the gate*

### Remote Grid
The remote grid must have an antenna to connect to a remote gate and a jump gate controller to control it.<br />
Inside the ship's controller, select the remote antenna and channel from the dropdown under "Jump Gates".<br />
If an antenna on that channel is connected to a valid jump gate, you will be able to control it as normal.

# Standard Antenna Controls

### "Channel 0 Active Jump Gate", "Channel 1 Active Jump Gate", "Channel 2 Active Jump Gate"
The jump gate this antenna will allow remote control of on channel 0, 1, and 2 respectively.
Jump gates currently controlled by another antenna or controller will not be shown.

### "Antenna Range"
The range (in meters) this antenna will broadcast at.
Antennas can only control jump gates remotely if in range.

### "Jump Gate Name"
This option specifies the name of the attached jump gate.
Names do not have to be unique and while they can be left blank, its better to name gates for organization purposes later.
This option only affects jump gates this antenna is attached to. To rename a jump gate connected remotely, use the jump gate controller.

### "Allowed Controller Settings"
These options specify what jump gate parameters a remotely connected controller can control.

Example: If "Allow Destination Change" is false, any controller remotely connecting to this gate won't be able to change the gate's destination

### "Controller Settings Channel"
This specifies which channel's controller settings to modify. All terminal controls and options below this correspond with the controller settings.

See [Controller Terminal Settings](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Jump-Gate-Controller-Terminal-Options) for a description on what each setting does.

The antenna settings set the base values for it's jump gate on the specified channel. Once a controller connects, any setting not allowed by this antenna will be replaced using the setting specified in this antenna.

For example, if you change this antenna's "Jump Space Radius" option to 100 meters and disabled the ability for remote controllers to affect the jump space, any controller connecting will use the 100 meter value as it's default.