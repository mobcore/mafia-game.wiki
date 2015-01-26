## Current state of design ##

As of January 25, 2015:
![](https://docs.google.com/drawings/d/11DYj6NqlaCLoFFxf1Osc_Zh9Joa34MG4G-1HV0RW5QU/pub?w=1128&h=552)

### Potential Issues ###
Unable to restore game state if the game crashes

Large program operation overhead throughout all stages
* Entire game program must be kept running to maintain data in Memory

## Breakdown into three-state design ##
Our new design breaks up our Mafia program into three different states.

In these states, we will not have a Mafia program running continuously. Instead, each time we interact with the program, we run a small command which modifies our Mafia databases and then terminates.

Player and Admin interactions with Mafia will be done through client interfaces. These interfaces will be running continuously. 

The advantage of this is that our main Mafia game data is safely stored in a database on disk. The Mafia program itself then cannot "crash" and go down in the middle of a two-week game. The only "crashable" section will be our client interfaces, which will not affect our game data if they crash.

## Setup state ##
![](https://docs.google.com/drawings/d/1BorarVhQSe-QFqGWD0vuQLhRQ5Ma09nmR7K3WC3lUA0/pub?w=1128&h=552)

### Lightweight admin CLI interface ###
Very few commands: player add/remove, role add/remove, role options, and start game

Commands would be single "linux" program that simply writes to the database then terminates
* mafia-admin add-player <PLAYER>
* mafia-admin add-role <ROLE>
* mafia-admin config-role <OPTIONS>
* mafia-admin start-game

### Interfacing to the admin CLI ###
* We can use scripting languages (ie. bash, python) to import common settings (ie. player options, player lists)
* We can create a GUI that will execute these CLI commands or run these scripts
* We can create a XMPP Facebook Messenger interface to execute these CLI commands or run these scripts

## Player Activity cycle ##
![](https://docs.google.com/drawings/d/1HRsr6ZpvWwe-BZ7fAVhutUh_I5M-H274R89Iyvk9kek/pub?w=1128&h=552)

### Asynchronous database modification ###
Players require very little interfacing:
* Set target(s)
* Write last wills
* Set Lynch target
Admins also require very little interfacing
* Observe game data
* Ban players
* Start the next game state (lynch/night actions)

Commands would be single "linux" programs that simply writes to the database then terminates
* mafia-player target <TARGET>
* mafia-player last-will <LAST-WILL>
* mafia-player lynch-target <TARGET>
* mafia-admin get-data
* mafia-admin ban <PLAYER>
* mafia-admin execute-night-actions
* mafia-admin execute-lynch

On each command, we do not need to import the database into memory. We can query and insert data into the database using SQL (via DatabaseManager object in our GameEngine package). This means that if a command crashes the program, there is minimal consequence as long as the database is unaffected.

### Interfacing with the CLI ###
Like with the setup, we can interface with the CLI via:
* scripts
* GUI
* XMPP Facebook Messenger

### Asynchronous Framework ###
We'll have to implement filelocks to ensure that multiple people trying to edit the database don't create conflicts.

## Action State (Lynch and Night Action execution) ##
![](https://docs.google.com/drawings/d/1nAuYqn3PHazgx0nLiU00QUJ0kqGg9xHVH4UwemBv0Jg/pub?w=1128&h=552)

### Automatic data crunching ###
During this state, there is no user interaction required. Our game engine will import all the data in the database into memory, execute all of the character actions, and rewrite the result into the database. 

We'll have to lock the database at this time to ensure that no writes occur while the GameEngine is processing.

### Keeping track of state ###
State can be tracked from within the database. We can add a table with a STATE value that we look up to verify the GameEngine's current state.

## Client/Server Design ##
Putting all of the above design together, the server/client model will be:
![](https://docs.google.com/drawings/d/1IcqaCC41J3Hp7UTBbP3qH_NjYpkcffu4rLKt382gAM4/pub?w=1534&h=587)

### Client Interfaces ###
We will decide which interfaces to implement and provide to our users.

### Importance of the CLI ###
The CLI interface will provide the universal access point to our GameEngine. By keeping the CLI as our main point of entry, we become more flexible in implementing our client interfaces. We'll also standardize the kind of data our clients will be able to modify, keeping our database safe from direct access.

Also, most minor design changes in the GameEngine will propagate only to our CLI, and hopefully not to our clients.

### Interface crashes ###
If one of our interfaces goes down, our players and our admins will be unable to play the game until they're running again.

This means that we'll need to setup a cronjob to act as a daemon. We'll write a server program to periodically check that our interfaces are still running and reboot our interfaces if they've crashed.

## Changes in Implementation ##

Todo.