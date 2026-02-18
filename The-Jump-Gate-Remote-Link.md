![Detached Jump Gate](https://github.com/Geocube101/Image-Database/blob/98210cfdef4f4b34194745d6351207cff9f65dd2/SpaceEngineers/IMJG/2025-07-10-18-34-59-910.png)

# Setup
The remote link allows jump gate drives on separate grids to form a single jump gate. A controller placed on either grid can control the gate.<br />
Remote links cannot connect to links on the same physical grid but can connect to links on subgrids or separate grids.<br />
Power usage of a remote link depends on the distance between it and it's attached link.<br />
Simply place down a remote link and select the desired link to connect to in it's control panel.

# Standard Link Controls
### "Target Remote Link"
The remote link to connect to. Once connected, the targeted link's grid will become a subgrid of this link's grid.<br />
A link may only be targeted if it passes all faction checks, is within the link's distance (1000 large and 500 small), is on the same channel, and is not on the same grid as this link.

### "Remote Link Channel"
The channel ID this link will accept connections on. Any link not on this link's channel cannot be connected to by this link.<br />
Accepted values are 0-65535.

### "Allow Unowned Factions"
Whether this link may connect or be connected to by a link owned by an unknown faction.

### "Allow Enemy Factions"
Whether this link may connect or be connected to by a link owned by an enemy faction.

### "Allow Neutral Factions"
Whether this link may connect or be connected to by a link owned by a neutral faction.

### "Allow Friendly Factions"
Whether this link may connect or be connected to by a link owned by a friendly faction.

### "Allow Owned Factions"
Whether this link may connect or be connected to by a link owned by an owned faction.

### "Show Connection Effect"
Whether to display the particle effect used when this link is connected.

### "Connection Effect Color"
The color used for the connection effect.<br />
"Show Connection Effect" must be enabled.
