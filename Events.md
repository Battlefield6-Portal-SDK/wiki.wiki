

## Cast a Raycast when Shooting

So what you can do is check every frame is a player is firing; 
const isFiring = mod.GetSoldierState(player, mod.SoldierStateBool.IsFiring);

It comes from SoldierState<x> enums

_- Disocvered by the legend BWBSoldya_