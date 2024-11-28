First go to:
```
/modules/game_features/features.lua
```

**1. Search for this code:**
```Lua
g_game.enableFeature(GameSequencedPackets)
```

And then change it:
```Lua
g_game.disableFeature(GameSequencedPackets)
```