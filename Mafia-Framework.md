Here's a brief idea for the architecture of the Mafia game we'll be making:

## Player
The Player class will be the validator framework to make sure that only valid player names can be used.
* A player must first be registered via **Player.register**. This should not be done anywhere other than in the GameEngine.
* A player can then be retrieved with **Player.get(_playername_)**. A valid object will be returned if the player has been registered. A null object will be returned otherwise.
The above two methods should be the only way to register or retrieve players. This will guarantee we only deal with valid player names and nobody named ph4g077h4xx0r can mess with our game while we're playing.

### Character
The character class is the abstract class from which all roles will inherit. This class keeps track of whether a person is alive, the name of the role, and the targets for the character's actions.
* A character is killed by calling **kill()**.
* The name of the character's role is retrieved with **getCharacterName()** (ie. Detective will return "Detective")
* Targets can be set with **setTarget()**. A List of Players is required as a parameter because some characters may target multiple Players. For characters which only target a single Player, a List of a single Player should be provided.
* **doAction()** will make the character perform his/her night action

## GameEngine
This is the heart and soul of the game. The GameEngine will be the interface that the game will be controlled with.
### Admin tools
These are the interfaces for the game admins
* **GameEngine.registerPlayer()** will register a player into the game
* **GameEngine.assignCharacters()** will eventually randomly assign all roles in the game to all registered players
* **GameEngine.assignCharacter()** assigns a single Player to a role
* **GameEngine.performNightActions()** has all characters perform all their night actions

### Player tools
These are the interfaces for the game players
* **GameEngine.setTarget()** has a Player set their targets for their role

### Character tools
These are the interfaces that the roles will use in their implementations
* **GameEngine.getCharacter()** gets another human player's role in the game