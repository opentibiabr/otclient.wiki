### Receiving custom opcode from the server

First go to:
```
/modules/gamelib/const.lua
```

Search for 

```
ExtendedIds = {
    Activate = 0,
    Locale = 1,
    Ping = 2,
    Sound = 3,
    Game = 4,
    Particles = 5,
    MapShader = 6,
    NeedsUpdate = 7
}
```

Add your custom extended opcode there (can't be greater than 255):

```Lua
ExtendedIds = {
    Activate = 0,
    Locale = 1,
    Ping = 2,
    Sound = 3,
    Game = 4,
    Particles = 5,
    MapShader = 6,
    NeedsUpdate = 7,

    MyCustomOpcode = 100,
}
```

Now on your module add the proper register and unregister method

```Lua
function init()
    ProtocolGame.registerExtendedOpcode(ExtendedIds.MyCustomOpcode, onExtendedOpcode)
end

function terminate()
    ProtocolGame.unregisterExtendedOpcode(ExtendedIds.MyCustomOpcode)
end

function onExtendedOpcode(protocol, opcode, buffer)
    -- the client received some data from the server, print it
    print("Received data: ", buffer)
end

```


### Sending custom opcodes to the server

On your module add this function to send some data to the server

```Lua
function sendOpcode(someData)
    local protocolGame = g_game.getProtocolGame()
    if protocolGame then
        -- Sending data to the server, print it
        print("Sending data: ", someData)
        protocolGame:sendExtendedOpcode(ExtendedIds.MyCustomOpcode, someData)
        return true
    end
    return false
end
```