# Mod Cheat Sheet

## Purpose

To provide some easy-to-access information about creating or converting a mod for Q2R.

### Client
#### Textures and HUD

In most sourceports, you must have both a palettized `pcx` or `wal` file present to set the dimensions of a texture or skin, then a truecolor texture (`png`, `jpg`) will paint over top of it.  If a client is missing the `pcx` or `wal` file, the texture will not know what dimensions it needs to constraint itself to and will be out of alignment/blown up.  This is also true for HUD elements.

In the rerelease, you can use palettized OR truecolor files independently from another, which means your 512x512 truecolor `.jpg` texture will look huge when you were expecting the 32x32 `.wal` file to set its size, so you will need to resize your truecolor textures accordingly.


***

### Gamelib
#### Messaging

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
 

#### DMFLAGS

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

#### Frame timings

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

More examples:

`knife->nextthink = level.framenum + (8000 * 10 / speed);`

to: 

`knife->nextthink = level.time + gtime_t::from_ms((8000 * 10) / speed);`
***
`knife->nextthink = level.framenum + 4;`

to:

`knife->nextthink = level.time + gtime_t::from_ms(4);`
***
`dropped->nextthink = level.framenum + 120 * HZ;`

to:

`dropped->nextthink = level.time + gtime_t::from_hz(120);`



#### P_ProjectSource

If your old P_Project source looked like this

```void P_ProjectSource(gclient_t* client, vec3_t point, vec3_t distance, vec3_t forward, vec3_t right, vec3_t result)```

and you called it like so

`P_ProjectSource(ent->client, ent->s.origin, offset, forward, right, start);`

convert to the new P_ProjectSource:

`P_ProjectSource(ent, ent->client->v_angle, offset, start, forward);`



#### vectoangles

Old vectoangles:

```void vectoangles (vec3_t value1, vec3_t angles)```


Old code:

`vectoangles(ent->velocity, move_angles);`

New code:

```
vec3_t move_angles;
move_angles = vectoangles(ent->velocity);
```

#### String copying
Examples:

```
ininame = gi.cvar("ininame", "action.ini", 0);
if (ininame->string && *(ininame->string))
	sprintf(inipath, "%s/%s", GAMEVERSION, ininame->string);
else
	sprintf(inipath, "%s/%s", GAMEVERSION, "action.ini");
```

to:

```
cvar_t* ininame;

ininame = gi.cvar("ininame", "action.ini", CVAR_NOFLAGS);
std::string filename;

if (ininame->string && *(ininame->string)){
    filename = ininame->string;
} else {
    filename = "action.ini";
}

std::string filepath = fmt::format("rerelease/{}/{}", GAMEVERSION, filename);
```

#### Player names

There's not an established single way to get the actual player name, historically you could always depend on `ent->client->pers.netname`

In LAN games for example, this may result in a value such as `$$P0`.  This has to do with the integration with Playfab, and if you aren't using it, you can run into this problem.

One suggestion has been to utilize `G_EncodedPlayerName()` such as `G_EncodedPlayerName( ent ).c_str()`
