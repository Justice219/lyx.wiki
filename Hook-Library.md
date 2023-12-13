## Hook Library
As an alternative to the Garry's Mod Hook library, ``lyx`` has its own wrapper on top.  
The main productivity change here is the OOP style functionality in contrast to built in hooks.  

``Lyx`` allows you to create a hook, and returns an ID for said hook, which all the hook functions use.  
Sure, it's not a real "object" per say, but it's very similar, and helps with speed.

## Functions
``function lyx:HookCall(name, ...)``

| Parameter | Type | Description |
|--|--| -- |
| name | string | The name of the Garry's Mod hook. (Ex.) playerInitialSpawn) |
| args | table | Runs a called hook with arguments. Uses internal hook.call |

This function genuinely shouldn't be used. Just use the actual hook.Call in game.  
This is just to complete full circle functionality of the library.


***


`` function lyx:HookStart(name, func)``
| Parameter | Type | Description |
|--|--| -- |
| name | string | The name of the Garry's Mod hook. (Ex.) playerInitialSpawn) |
| func | function | Runs a called hook with arguments. Uses internal hook.call |

### Returns
| Parameter | Type | Description |
|--|--| -- |
| id | int | A number value to be used within the hook library. Allows you to remove the hook, etc |

### Example
```lua
local test = lyx:HookStart("lyx_test", function(...)  -- Let's actually start the hook.
    local args = {...}                                -- This returns an ID for the hook to ease removing it.
    print(args[1])                                    -- Takes all arguments, you need to know what index to use.
end)       
```

***


``function lyx:HookRemove(name, id)``
| Parameter | Type | Description |
|--|--| -- |
| name | string | The name of the Garry's Mod hook. (Ex.) playerInitialSpawn) |
| id | int | The hook id that you want to be removed. |

### Example
```lua
local test = 23 -- some random id
lyx:HookRemove("lyx_test", test) -- let's remove the Garry's Mod hook "lyx_test" with the id of the variable test.
```

# In action
Here is a simple example of how the hook library works.
```lua
----------------------------------------------------------------------------------------------------------------------
--Going to be honest, this honestly doesnt do anything the normal gmod hook library cant do. You could use either 🤷.
--The real plus of using the lyx library is auto generating IDs for your hooks.

-- Here is an example of how to use the lyx hook library.
----------------------------------------------------------------------------------------------------------------------
local function ExampleHook()
  lyx:HookCall("lyx_test", "Hello World!")            -- This or the hook.Run function can be used.
end

local test = lyx:HookStart("lyx_test", function(...)  -- Lets actually start the hook.
    local args = {...}                                -- This returns an ID for the hook to ease removing it.
    print(args[1])                                    -- Takes all arguments, you need to know what index to use.
end)                                                  -- This is a sort of example on how to access arguments.

ExampleHook()                                         -- Lets call the function to create a hook call.

lyx:HookRemove("lyx_test", test)                      -- Lets remove just to keep random hooks off the server.
----------------------------------------------------------------------------------------------------------------------
```

# Conclusion

Use this library if you'd like. I only use it as i plan on internally storing what hooks are used so they can be configured
within the ```lyx``` panel. For example, being able to stop a hook from running while testing, or removing one on the fly.
