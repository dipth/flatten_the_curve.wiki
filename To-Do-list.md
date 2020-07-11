**Welcome to the flatten_the_curve To-Do list!**

Player:
* Interact - pickup stuff...
* Spray - press a button and character spray in the direction character is facing...
* Toilet paper - press/hold a button and character stop movement and you can aim the direction you want to throw the TP...

***

NPC:
* Walking with avoidance - move NPC, shoot out 6 raycasts which is used to avoid stuff and choose a new direction(Perhaps use a sphere cast ??)...
* Behaviour models - the NPC behaves in a certain way depending on the behaviour model
* * Wanderer(Standard, walks around and not much else)
* * Party goer(Faster, if it meets other Party goer it will stop and throw a party which attracks other Party goers)
* * FTBA(AKA the retard, they will attack player on sight, if they meets other retards they will start a protest, will attack 5G towers(If they ends up in the game))
* Getting sprayed - If they get sprayed from the player, then they will run away choosing the opposite direction to the player, this way we can guide them.
* Getting within radius of TP - They should rush towards it, depeding on their behaviour spraying should take priority to TP.

***
Emote system:
* Used to express feelings...
* Should perhaps be a Interface or class NPC/Player can inherit...
* Function that when called will show the emote connected to the emotion...

***
Pickups:
* Disinfection flask - the player can pick these up to use them to keep the exposure down...
