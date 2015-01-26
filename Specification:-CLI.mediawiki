= CLI output =
The CLI provides an interface for all client-facing interfaces to interact with our Mafia GameEngine and our Mafia databases.

In order for all commands to be uniform in behaviour, they will all conform to the following specifications:

 Can be called on a single Linux command line

 Prints "Success: [additional info]" and exits with error code 0 on success

 Prints "Failure: [additional info]" and exits with error code 1 on failure

= Admin Setup CLI =

All administrative setup CLI commands will be in the form
 mafia-setup <COMMAND> <PARAMS>

mafia-setup commands will be used to set up a Mafia game.

== Supported Commands ==

==== mafia-setup player-add [PLAYER_NAME] ====
Registers a player to the Mafia game.
==== mafia-setup player-remove [PLAYER_NAME] ====
Removes a player from the Mafia game.
==== mafia-setup role-add [ROLE_NAME] ====
Adds a role to the Mafia game. This means that this role will be used in this round of Mafia.
==== mafia-setup role-remove [ROLE_NAME] ====
Removes a role from the Mafia game. This means that this role will not be used in this round of Mafia.
==== mafia-setup role-set-options [ROLE_NAME] [ROLE_OPTION] ====
Sets role-specific options for this game of Mafia. 
''(currently not an available command)''
==== mafia-admin game-clear ====
Resets the current game configuration. All players are removed from the Mafia game. All roles are removed from the Mafia game. All options are set to default.
''(implementation: DatabaseManager.init() resets the database)''
==== mafia-setup game-start ====
Starts the Mafia game. All added players will be randomly assigned a role.

= Admin Game CLI = 

All administrative CLI commands will be in the form
 mafia-admin <COMMAND> <PARAMS>

mafia-admin commands will be used to moderate the game.

== Supported Commands ==

==== mafia-admin player-ban [PLAYER_NAME] ====
Bans a player. This player will be "killed".
==== mafia-admin player-data [PLAYER_NAME] [OPT_DATA_FILEDNAME] ====
Retrieves a specified player's data.
==== mafia-admin game-data ====
Retrieves the game data.
==== mafia-admin game-history [OPT_DAY_COUNT] ====
Retrieves all of the play-by-play records. OPT_DAY_COUNT will return only the play-by-play record of the specified day. ''(not yet implemented)''
==== mafia-admin game-execute-night-actions ====
Ends the day and executes all night actions. A new day will begin after this command. All player targets will be reset. All lynch votes will be reset.
==== mafia-admin game-execute-lynch ====
Counts up the lynch votes and lynches the most popular target. All player lynch votes will be reset.

= Player Game CLI =

All Game administrative CLI commands will be in the form
 mafia-player <USER_NAME> <COMMAND> <PARAMS>

mafia-player commands will be used for players to interact with the game.

mafia-player commands require a username so that the command knows which player's information to modify. Our client interfaces will have to deal with authentication. It would be much simpler if we didn't deal with that here.

== Supported Commands ==

==== mafia-player [USER_NAME] target-action [PLAYER_NAME...] ====
Sets the target(s) for a user's night action.
==== mafia-player [USER_NAME] target-lynch [PLAYER_NAME] ====
Set the target as a user's lynch vote.
==== mafia-player [USER_NAME] set-last-will [LAST_WILL] ====
Set's the user's last will.
==== mafia-player [USER_NAME] get-info [OPT_DATA_FIELDNAME] ====
Retrieves a user's specified data.

= Definitions =
==== Player Data ====
Player data will be information on the following:
* Real-world name
* Mafia Role
* Mafia affiliation (Side)
* Alive/Dead
* List of night action targets
* Lynch vote target
* Last Will
* Class specific information (ie. Veteran fired his shot?)
* Game-specific options (ie. Investigator results)
* [admin only] Doused

==== OPT parameters ====
OPTional parameters will act as filters for a command.

For example
 mafia-player get-info
 > returns all information about the player
 > eg. name, role, last-will info, targets, etc
 mafia-player get-info last-will
 > returns only last-will information

==== [...] parameters ====
List... parameters will have an unspecified number of parameters.

For example
 mafia-player "Derek" set-target "Harris" "Connie" "Kaibo"
 > Sets Harris, Connie and Kaibo as Derek's night action targets.

= Rationale for Specifications = 
The CLI provides an interface for all client-facing interfaces to interact with our Mafia GameEngine and our Mafia databases. We want them to be uniform in behaviour so that they can be easily integrated into scripts (bash, python, etc). Our scripts can then easily error-check and easily extract information to be displayed to the user.

In order for all commands to be uniform in behaviour, they must all conform to the following specifications:

==== Can be called on a Linux command line ====

As long as each command can be called in a single line in a Linux terminal, it is acceptable.

''mafia-player "Derek" set-target "Eleanor"''

''java Mafia.CLI mafia-player "Derek" set-target "Eleanor"''

Java preambles are permitted. We can always use aliases to shortcut around the java preambles.

==== Prints "Success: [additional info]" and exits with error code 0 on success ====

This is required in case we decide to use scripts. Having uniform output and exit codes will make it easy to verify that our command executed successfully. We can also have scripts <code>grep</code> for our success message if they are all formatted this way.

==== Prints "Failure: [additional info]" and exits with error code 1 on failure ====

Same as above.
