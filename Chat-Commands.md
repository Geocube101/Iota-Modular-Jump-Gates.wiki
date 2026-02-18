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
This modification is local only.<br />

*Requires Admin: false*<br />
*Syntax: `/imjg debug [true|false]`*

# "help"
Displays a list of all commands if no argument was supplied otherwise displays help on the specified command or sub-command.<br />

*Requires Admin: false*<br />
*Synax: `/imjg help [command [subcommands...]]`*

# "gate"
Command namespace holding various gate related subcommands.<br />

*Requires Admin: false*<br />
*Synax: `/imjg gate <subcommand>`*

## "gate > info"
Shows various bits of information about the closest jump gate within 1500 meters.<br />
Some information related to the position of a gate will remain hidden if not an admin.<br />

*Requires Admin: false*<br />
*Synax: `/imjg gate info`*

## "gate > rescan"
Forces the jump gate to rebuild the physical detector and re-get all contained jump space entities.<br />
This command does the same thing as the "Rescan Entities" button in the jump gate controller terminal.<br />
If target is "all" (the default) - Forces all gates to rescan entities.<br />
If target is "nearest" - Forces the closest gate within 1500 meters to rescan all entities.<br />

*Requires Admin: true*<br />
*Synax: `/imjg gate rescan [all|nearest]`*

## "gate > jump"
Activates the nearest jump gate within 1500 meters.<br />

*Requires Admin: true*<br />
*Synax: `/imjg gate jump`*

## "gate > nojump"
Cancels the activation of the nearest jump gate within 1500 meters.<br />

*Requires Admin: true*<br />
*Synax: `/imjg gate nojump`*

# "construct"
Command namespace holding various construct related subcommands.<br />

*Requires Admin: false*<br />
*Synax: `/imjg construct <subcommand>`*

## "construct > info"
Shows various bits of information about the closest construct within 1500 meters.<br />
Some information related to the position of a construct will remain hidden if not an admin.<br />

*Requires Admin: false*<br />
*Synax: `/imjg construct info`*

## "construct > rebuildgates"
Forces the construct to rebuild all jump gates.<br />
This command does the same thing as the "Reconstruct Gates" button in the jump gate controller terminal.<br />
If target is "all" (the default) - Forces all constructs to rebuild their jump gates.<br />
If target is "nearest" - Forces the closest construct within 1500 meters to rebuild its jump gates.<br />

*Requires Admin: true*<br />
*Synax: `/imjg construct rebuildgates [all|nearest]`*

# "logfile"
Command namespace holding various log-file related subcommands.<br />

*Requires Admin: false*<br />
*Synax: `/imjg logfile <subcommand>`*

## "logfile > count"
Shows the current number of mod-specific log files on the client or server.<br />
Querying the server count requires admin access.<br />
The last argument specifies whether to query server (true) or client (false). These are the same on singleplayer.<br />

*Requires Admin: false*<br />
*Synax: `/imjg logfile count [true|false]`*

## "logfile > delete"
Deletes any number of mod-specific log files off of the client or server.<br />
Deleting server files requires admin access.<br />
The second argument specifies whether to target server (true) or client (false). These are the same on singleplayer.<br />
The last argument specifies the number of log files to keep, sorted by most recent.<br />
If the last argument is not specified, it will default to [MaxStoredModSpecificLogFiles](https://github.com/Geocube101/Iota-Modular-Jump-Gates/wiki/Configuration#maxstoredmodspecificlogfiles)

*Requires Admin: false*<br />
*Synax: `/imjg logfile delete [true|false] [keep_count]`*
