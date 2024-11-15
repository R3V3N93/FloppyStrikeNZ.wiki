```C++
int GetPlayerNumberFromTid(int tid)
```
Gets the playernumber of the given player tid

> #### NOTE!
> The function simply deducts a specific number from the tid to return the player, hence the playernumber may not be accurate if the given tid is NOT the a player's tid

### Parameters
- ``int tid`` : The tid of the desired player. As said above, if it's not a tid of a player, it may result in unwanted value.
### Return Values
- ``integar`` : Returns the PlayerNumber.