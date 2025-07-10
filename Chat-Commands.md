# "reload"
Reloads the current mod configuration from file.<br />

**If on client:**
* Sends request to server for mod-config reload
* If successful, broadcasts config change to clients

**If on singleplayer or server:**
* Reloads mod configuration from file
* Broadcasts to clients if locally hosted

*Requires Admin: true*<br />
*Syntax: `/imjg reload`*

# "debug"
Sets or toggles debug draw.<br />
This modification is local only
*Requires Admin: false*<br />
*Syntax: `/imjg debug [true|false]`*