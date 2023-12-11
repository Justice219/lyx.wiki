Within ``lyx``, you are able to create chat commands on the fly using a simple function call.  
With this function call, you are able to specify a function to be called on its run.  
All chat commands by default support arguments.

# Functions
``function lyx:ChatAddCommand(name, data, debug)``
| Parameter | Type | Description |
|--|--| -- |
| name | string | The name of the chat command to be used. |
| data | table | The table of arguments to be used for the command. (a prefix, and the callback function) |
| debug | boolean | Is this command a debug command? currently does nothing :( |

### Example
```lua
    lyx:ChatAddCommand("test", {
        prefix = "!",
        func = function(ply, args)
            ply:ChatPrint("Hello " .. ply:Nick() .. "!")
        end
    }, false) 
```
This example creates a simple ``test`` command that prints the players nickname in chat.  
All chat commands are required to be serversided or they wont work. The library is currently only server supported.

``function lyx:ChatRunCommand(name, ply, args)``
| Parameter | Type | Description |
|--|--| -- |
| name | string | The name of the chat command to be used. |
| ply | player | The player objects to run the command | 
| data | table | The table of arguments to be used for the command|

This function is used internally already by the chat command hook.  
You can use this for sure, but i have no ideas of practical application.  