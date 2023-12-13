# Welcome
Now currently, Lyx doesn't allow for actual npc creation, as in actual base npc's.  
But, it does allow for a wrapper that can be used to instantiate npc enemies really fast and easy.  

There isn't currently much functionality, but it is there.

# Functions
``function lyx:NPCSpawn(path, data)``
| Parameter | Type | Description |
|--|--| -- |
| path | string | The npc class string |
| data | table | The table of arguments to be used for the npc. |

Spawns an NPC with the given data. Allows for a callback function when the npc dies.

### Returns
| Parameter | Type | Description |
|--|--| -- |
| npc | entity | The created npc object |

### Example
```lua
lyx:NPCSpawn("npc_monk", {
    pos = Vector(294.992615, 45.469769, -84.019943), -- vector pos for the npc spawn
    ang = Angle(0, 0, 0), -- angle to face
    health = 5, -- its health
    death = function(npc, attacker, inflictor) -- returns the npc object, its attacker, and inflictor.
        attacker:ChatPrint("You have killed the npc!")
    end
})
```

***

``function lyx:NPCKill(npc)``
| Parameter | Type | Description |
|--|--| -- |
| npc | entity | The npc object to be killed |

Kills the NPC and calls its callback function. Should only be used with NPC's created by ``lyx:NPCSpawn()`` as it uses a .id value added onto their objects.