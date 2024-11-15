```C++
bool IsZombie(int pnum, bool host)
```
Checks if a player with given PlayerNumber is a zombie. If ``host`` is true, checks if the player is a host zombie.
### Parameters
- ``int pnum`` : The PlayerNumber of the desired player.
- ``bool host`` : If true, checks if the player is a host zombie.
### Return Value:
- ``true`` : Corresponding player is a zombie.
- ``false`` : Corresponding player is not a zombie.