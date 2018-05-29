Implemented a prototype for the combat system in jsFiddle: https://jsfiddle.net/3oey09yu/20/

3 options to battle with that operate in a rock-paper-scissor type fashion:

* Attack
* Dodge
* Feint / Trick

Each pokemon will also have an affinity for one of those moves. When they successfully counter a move with their affinity move it will do an additional point of damage.

* Attack > Feint
* Dodge > Attack
* Feint > Dodge

I'm considering a 4th affinity, called Balanced, which would cancel any damage and gain 1 hp back for that pokemon if they happened to select the same move as the opponent. That is not currently implemented in the prototype.