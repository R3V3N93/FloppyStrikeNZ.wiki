```C++
bool CSCheckInfection(int pnum)
```
> This function is usually for debugging. If you want to simply check if a player is a zombie or not, look into [[IsZombie()]].

Checks if a zombie player with give player number meets following criterions:
- Player exists in the game
- Player is alive
- Player is in proper zombie class (CSOZombie, CSOZomibie_host)
- Player has proper zombie weapons (CSOZombieKnife_Normal, CSOZombieKnife)
- Player has zombie vision power up (Zombieeye)
- Player has appropriate species (CSZombie)

### Parameters
- ``int pnum`` : the PlayerNumber of the desired player.

### Return values
- ``true`` : It means that the zombie player has no problems.
- ``false`` : It means that the zombie player has at least one problem, and will log the following problem.
