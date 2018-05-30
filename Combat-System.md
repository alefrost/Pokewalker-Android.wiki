Implemented a prototype for the combat system in jsFiddle: https://jsfiddle.net/3oey09yu/26/

3 options to battle with that operate in a rock-paper-scissor type fashion:

* Attack
* Dodge
* Feint / Trick

Each pokemon will also have an affinity for one of those moves. When they successfully counter a move with their affinity move it will do an additional point of damage.

* Attack > Feint
* Dodge > Attack
* Feint > Dodge

I'm considering a 4th affinity, called Balanced, which would cancel any damage and gain 1 hp back for that pokemon if they happened to select the same move as the opponent. That is not currently implemented in the prototype.

Each pokemon will also have **one** type, the same way the TCG is. This type will be chosen from any of the types the pokemon can be (e.g. You can catch 2 Pidgey and one could be a NORMAL type and the other could be a FLYING TYPE. Wormadam could be BUG, GRASS, STEEL, or GROUND based on the form). 

* Type advantage will contribute to damage when landing a hit. 
* Type combinations that would yield no effect are just treated the same as not very effective. 

Mega Evolution, when implemented, could increase the base damage OR max HP of the mega-evolved pokemon.

Z Moves, when implemented, will do increased damage and can only be avoided/cancelled if both pokemon use a Z move at the same time. However, the user must rest the next turn, which will allow the opponent a free turn to hit with any move.