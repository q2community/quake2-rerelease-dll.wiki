# Mod Cheat Sheet

## Purpose

To provide some easy-to-access information about creating or converting a mod for Q2R.

### Messaging

Names that begin with `Loc` indicate that the function requires a location to print, from this enum:

```
enum print_type_t
{
    PRINT_LOW = 0,	  // pickup messages
    PRINT_MEDIUM = 1,     // death messages
    PRINT_HIGH = 2,	  // critical messages
    PRINT_CHAT = 3,	  // chat messages
    PRINT_TYPEWRITER = 4, // centerprint but typed out one char at a time
    PRINT_CENTER = 5,     // centerprint without a separate function (loc variants only)
    PRINT_TTS = 6,        // PRINT_HIGH but will speak for players with narration on

    PRINT_BROADCAST = (1 << 3), // Bitflag, add to message to broadcast print to all clients.
    PRINT_NO_NOTIFY = (1 << 4) // Bitflag, don't put on notify
};
```
If you don't need to supply variable arguments for var replacement, you can use 
* `Client_Print(ent, msg)` to print directly to a client
* `Center_Print(ent, msg)` to center print directly to a client
* `Broadcast_Print(ent, msg)` to broadcast to all connected clients
* `Com_Print(msg)` to print to non-client targets (logs, console, etc)
* `Com_Error(msg)` to print error messages

***
All `gi.Loc...` functions can take variable arguments:

`gi.LocClient_Print()` is used to send a message directly to a client, and specifies where the message will be displayed.  It can take variable arguments, as in this example:
```
gi.LocClient_Print(ent, PRINT_MEDIUM, "%s died!", ent->client->pers.netname);
```

`gi.LocBroadcast_Print()` is used to broadcast a message to all connected clients, and uses the same `print_type_t` parameter.

If you want to only Center Print to a client, use `gi.LocCenter_Print()`.

`gi.Com_PrintFmt()` and `gi.Com_ErrorFmt()` operate the same as `Com_Print()` and `Com_Error()` except they can take a variable set of arguments for variable replacement.


***
 

### DMFLAGS

The classic `DMFLAGS` has been revamped, and can be directly accessed via cvar integers.

Classic method:
```
// dmflags->value flags
#define DF_NO_HEALTH            1
...

if (flags & DF_NO_HEALTH)
...
```

Q2R method:
```
cvar_t* g_no_health;
...

g_no_health = gi.cvar("g_no_health", "0", CVAR_NOFLAGS);
...

if (g_no_health->integer)
...
```

Here is the list of vanilla Q2R dmflags:
```
g_no_health
g_no_items
g_dm_weapons_stay
g_dm_no_fall_damage
g_dm_instant_items
g_dm_same_level
g_friendly_fire
g_dm_force_respawn
g_dm_force_respawn_time
g_dm_spawn_farthest
g_no_armor
g_dm_allow_exit
g_infinite_ammo
g_dm_no_quad_drop
g_dm_no_quadfire_drop
g_no_mines
g_dm_no_stack_double
g_no_nukes
g_no_spheres
g_teamplay_armor_protect
g_allow_techs
```

### Frame timings

In Classic Q2, the `level` struct used a `framenum` to count the number of frames since the level loaded
In Q2R, the `level` struct uses the `time` value

Examples:

Old code:

`ent->nextthink = level.framenum + 10 * HZ;`

New code:

`ent->nextthink = level.time + 10_sec;`


Old code:

`(level.framenum & 8)`

New code:

`( (level.time % (16 * FRAMETIME)) >= (8 * FRAMETIME) )`


`(level.time.milliseconds() % 2000) >= 1000` == 1 second
