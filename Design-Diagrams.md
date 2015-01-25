## Current state of design ##

As of January 25, 2015:
![](https://docs.google.com/drawings/d/11DYj6NqlaCLoFFxf1Osc_Zh9Joa34MG4G-1HV0RW5QU/pub?w=1128&h=552)

#### Potential Issues ####
* Unable to restore game state if the game crashes
* Large program operation overhead throughout all stages
** Entire game program must be kept running to maintain data in Memory

## Breakdown into three-state design ##

### Setup state ###
![](https://docs.google.com/drawings/d/1BorarVhQSe-QFqGWD0vuQLhRQ5Ma09nmR7K3WC3lUA0/pub?w=1128&h=552)

#### Lightweight admin CLI interface ####
* Very few commands: player add/remove, role add/remove, role options, and start game
* Commands would be single "linux" program that simply writes to the database then terminates
** mafia-admin add-player <PLAYER>
** mafia-admin add-role <ROLE>
** mafia-admin config-role <OPTIONS>
** mafia-admin start-game

#### Interfacing to the admin CLI ####
* We can use scripting languages (ie. bash, python) to import common settings (ie. player options, player lists)
* We can create a GUI that will execute these CLI commands or run these scripts
* We can create a XMPP Facebook Messenger interface to execute these CLI commands or run these scripts

### Player Activity cycle ###
![](https://docs.google.com/drawings/d/1HRsr6ZpvWwe-BZ7fAVhutUh_I5M-H274R89Iyvk9kek/pub?w=1128&h=552)

#### Asynchronous database modification ####
* Players require very little interfacing:
** Set target(s)
** Write last wills
** Set Lynch target
* Admins also require very little interfacing
* Observe game data
* Ban players
* Start the next game state (lynch/night actions)

* Commands would be single "linux" program that simply writes to the database then terminates

### Night cycle ###
![](https://docs.google.com/drawings/d/1nAuYqn3PHazgx0nLiU00QUJ0kqGg9xHVH4UwemBv0Jg/pub?w=1128&h=552)