# Anatomy of the Play By Play Output
One of the multiple outputs of the GameEngine Action is the _play by play_ of the previous nights events. The typical format of the play by play is as follows :

> 1. **Derek** (Mayor) reveals himself
1. **Reanne** (Witch) controls **Kingsley** (Mafioso) to shoot **Derek** (Mayor). **Derek** (Mayor) dies.
1. **Don** (Bus Driver) switches **Christina** (Serial Killer) and **Kayla** (Sheriff)
1. **Daniel Lin** (Escort) blocks **Johnny** (Vigilante)
1. **Stephen** (Doctor) protects **Mason** (Investigator)
1. **Kingsley** (Mafioso) shoots **Eddie** (Veteran) but is redirected by **Reanne** (Witch) to shoot **Derek** (Mayor).
1. **Christina** (Serial Killer) kills **Johnny** (Vigilante). **Johnny** (Vigilante) dies.
1. **Kayla** (Sheriff) investigates **Johnny** (Vigilante). Returns Not Suspicious
1. **Jordan** (Sheriff) investigates **Nathan** (Mass Murderer). Returns Not Suspicious
1. **Mason** (Investigator) investigates **Christina** (Serial Killer) but **Kayla** (Sheriff) and **Christina** (Serial Killer) are switched. Returns Sheriff or Mafioso. 
1. **Andy** (Investigator) investigates **Mason** (Investigator). Returns Investigator or Consigliere.
1. **Nathan** (Mass Murderer) visits **Kayla** (Sheriff) but **Kayla** (Sheriff) and **Christina** (Serial Killer) are switched hence **Nathan** (Mass Murderer) visits **Christina** (Serial Killer). **Mason** (Investigator) visits **Christina** (Serial Killer) but **Mason** (Investigator) is healed by **Stephen** (Doctor). Christina left her house so Nathan kills no one.

>DEAD: **Derek** (Mayor) due to Reanne (Witch) controlling Kingsley (Mafioso) and **Johnny** (Vigilante) due to Christina (Serial Killer)

_Adapted from MAFIA: Christmas Edition Play By Play (December 22, 2014)_ Note also, that the above play by play is human generated and the actual proposed play by play format will be discussed below

The Play By Play is an important document that explains the mechanics that arose from that particular night hence has to be generated to full detail. The last line is what gets delivered as "Mafia Daily"

# Proposed Added Fields
### To Character
* _possessor_ : Player (Typically Witch) that controls the player
* _blocker_ : Player (Typically Escort and Consort) that blocks the player
* _killer_ : Player that kills the player
* _driver_ : Player (Bus Driver) that switches the player
* _healer_ : Player (Typically Doctor or Bodyguard) that saves the player

These fields are only the special players that change the outcome of the player's night action. (e.g. no _massmurderer_ because he/she would be in _killer_)

# Output of doAction()