# Introduction

Obviously simply spawning in your song directly isn't enough. It's incredibly likely the distances are too short, or it spawned in the wrong direction, or you want it to start at a very specific location. I have a few functions to accomodate for those.

For reference, this is what the command accepts again:

```Lua
c_shellsfromtable(song, startpos, placementfn, spacing_mult)	
```

# startpos

As its variable name suggests, startpos is the exact position when your song starts. If you don't input anything for it or flat out type `nil`, it'll default to your cursor's position. To declare a custom startpos you need a table with 3 values, each with the keys `x`, `y`, and `z`. Like:

```Lua
c_shellsfromtable(MYSONGS.thelick, { x = 90, y = 0, z = -300 })
```
	
The keys specifically must be called x, y and z. I forgot why but that's just how it is. Generally your `y` value should be 0 as most of the game occurs on the same "elevation", for lack of better word. Instead of creating a coordinates table inside the function call, why don't we use a variable? The ingame console is basically a Lua compiler after all.

```Lua
local coords = { x = 90, y = 0, z = -300 }
c_shellsfromtable(MYSONGS.thelick, coords)
```
	
Nice and simple! This also has the added benefit of allowing you to call `coords` for the `startpos` of multiple songs at the same time, instead of manually writing the table over and over again.

## The global STARTPOS table
But one little gripe I have is that I hate having to type the `x`, `y` and `z` keys manually! This is especially frustrating during testing when I was spawning a LOT of songs and had to determine the coordinates very frequently. So I created a global table called `STARTPOS` that contains 2 functions. These functions automatically return a table with 3 values set to keys of `x`, `y` or `z`.

```Lua
-- This is found in modmain.lua, the environment has been set to GLOBAL.
STARTPOS = {}
STARTPOS.PLAYER = function(num) -- if no input for player_num, it will default to you.
	local player = AllPlayers[num] or ThePlayer
	local coords = {}
	coords.x, coords.y, coords.z = player.Transform:GetWorldPosition()
	return coords
end

STARTPOS.COORDS = function(x,y,z) 
	local coords = {}
	y = y or 0
	if x == nil or z == nil then -- if no input for x or z, 
		return nil  -- startpos will default to the coordinates under your cursor.
	else
		coords.x, coords.y, coords.z = x,y,z 
		return coords
	end
end	
```
	
	
### `STARTPOS.PLAYER(num)`

The function `STARTPOS.PLAYER(num)` gets the position of a player and returns a table of those coordinates. The reason we can't just use `ThePlayer.Transform:GetWorldPosition` is because it just returns 3 numbers! 

If you did something like `local here = { ThePlayer.Transform:GetWorldPosition) }` then you'll have a table with keys 1, 2 and 3. That's where this function comes in. 

If you simply call `STARTPOS.PLAYER()` as is then it'll return a table of coordinates of **your** current position. This can be handy for spawning shell bell songs right on top of you. 

You can also call `STARTPOS.PLAYER(num)` where `num` is a player number of someone on the server. If you're confused, hit the `TAB` key while playing in a world to see which players are assigned to which numbers.

You can fine tune the coordinates by declaring a variable, then applying simple math operations to each key and overwriting that key. Like so:

```Lua
local here = STARTPOS.PLAYER()
here.x = here.x - 30
here.z = here.z + 15
```

Or you can even just declare a new value for them!

```Lua
local here = STARTPOS.PLAYER()
here.x = 100
here.z = -200	
```

### `STARTPOS.COORDS(x,y,z)`
The function `STARTPOS.COORDS(x,y,z)` allows for a very fine tuning of coordinates. It takes 3 inputs and assigns them each to the respective coordinate value and returns those coordinate values in a table with x,y,z keys. 

For example I can say `local here = STARTPOS.COORDS(90, 0, -300)` and `here` will automatically be a table with those 3 values set to `x`, `y` and `z` keys respecitvely! I can then call the local table `here` for the `startpos` parameter like so:

```Lua
local here = STARTPOS.COORDS(90, 0, -300)
c_shellsfromtable(MYSONGS.thelick, here)
```
	
Just like `STARTPOS.PLAYER()`, if you set a local variable which calls and runs this function you can manipulate the keys!

```Lua
local here = STARTPOS.COORDS(100, 0, 300)
here.x = here.x - 30
here.z = here.z + 15
```

Again, you can also just declare a new value for them.

```Lua
local here = STARTPOS.COORDS(100, 0, 300)
here.x = 150
here.z = -200
```

This is especially handy when you're spawning in multiple songs but you can to separate them a bit. For example here is what I did for my arrangement of "Whiplash":

```Lua
local here = STARTPOS.COORDS(400, 0, -326)	-- center line
local dir = PLACEMENT_FN.NORTHWEST
local mult = 5
c_shellsfromtable(MYSONGS.whiplash_melody, here, dir, mult)
local old = here.z
here.z = old - 1 -- left side
c_shellsfromtable(MYSONGS.whiplash_bass, here, dir, mult)
here.z = old + 1 -- right side
c_shellsfromtable(MYSONGS.whiplash_bass, here, dir, mult)
```

> You may be confused about the `local dir = PLACEMENT_FN.NORTHWEST` and `local mult = 5`. I'm just about to get into that!

# placementfn

`placementfn` is a function that determines the way your shells are lined up. Here's how it's defined under `consolecommands.lua`:

```Lua
placementfn = placementfn or function(currentpos, multiplier)
	-- Default placementfn spawns shells in a straight line along world x
	return Vector3( currentpos.x - 1 * multiplier, 0, currentpos.z)
end
```

Basically it spawns a straight line in the North West compass direction by default. It takes the starting position and subtracts 1 from the `x` coordinate each time and returns those new coordinates.

I created a global table called `PLACEMENT_FN`. It contains a whole bunch of functions that you can call as variables for this so you have more options. N, NE, W, NW, E, SW, S, SE all the possible directions you can spawn a shell bell song, assuming you want to do so in a straight line. I didn't see the need for stuff like curved lines or the like, but there may be folks out there who want that.

## The global PLACEMENT_FN table

```Lua
-- Placement Fns
local function MakeDirFn(x_mult, z_mult)
    local ret_fn = function(pos, mult)
        return Vector3(
            pos.x + (mult * (x_mult or 0)), 
            0,
            pos.z + (mult * (z_mult or 0))
        )
    end
    return ret_fn
end

local mult = 1
local directional_fns = {
    N = MakeDirFn(-mult, mult),
    NE = MakeDirFn(nil, -mult),
    E = MakeDirFn(-mult, -mult),
    SE = MakeDirFn(mult, nil),
    S = MakeDirFn(mult, -mult),
    SW = MakeDirFn(nil, mult),
    W = MakeDirFn(mult, mult),
    NW = MakeDirFn(-mult, nil),
}

directional_fns.__index = directional_fns

local dir_list = {
    NORTH = "N",        NORTHEAST = "NE",
    EAST = "E",         SOUTHEAST = "SE",
    SOUTH = "S",        SOUTHWEST = "SW",
    WEST = "W",         NORTHWEST = "NW",
}

for k, v in pairs(dir_list) do
    directional_fns[k] = directional_fns[v]
end

PLACEMENT_FN = {}
setmetatable(PLACEMENT_FN, directional_fns)
```

So all the valid keys of PLACEMENT_FN you can call are N, E, S, W, NE, SE, SW, NW.

You can also use NORTH, EAST, SOUTH, WEST, SOUTHEAST, SOUTHWEST and NORTHWEST, as they refer to the exact same function in memory as their counterparts.

## How they work

Unlike the previous functions, you don't need to invoke the function using parentheses `()`! You can simply call it like this:

```Lua
local here = STARTPOS.COORDS(90, 0, -300)
c_shellsfromtable(mysongs.thelick, here, PLACEMENT_FN.SE)
```

> This is because we're passing a function through rather than invoking it right there and then. 
>
> The `placementfn` parameter is sent down the command to be invoked later on. It is then set to take the `startpos` and `spacing_multiplier` values as inputs in the middle spawning in the shells within the definition of `c_shellsfromtable` .

```Lua
for i, notes in ipairs(song) do
	local applied_spawning_pos

	if notes.t == nil then
		spawning_pos = placementfn(spawning_pos, spacing_multiplier)
		applied_spawning_pos = spawning_pos
	else
		applied_spawning_pos = placementfn(spawning_pos, notes.t * spacing_multiplier)
	end
-- rest of the function in this sample is cut off for brevity.
``` 

# spacing_mult

It's exactly what it says. Whatever number you input here is multiplied to all the `t` values. I always use this because my code on its own sets the note durations to be a super close to each other. I generally declare a local variable set to a number as my `spacing_mult`, especially if I'm spawning in multiple songfiles and I want to fine tune the tempo quickly. Let's look again at my "Whiplash" arrangement:

```LUA
local here = STARTPOS.COORDS(400, 0, -326)	-- center line
local dir = PLACEMENT_FN.NORTHWEST
local mult = 5
c_shellsfromtable(MYSONGS.whiplash_melody, here, dir, mult)
local old = here.z
here.z = old - 1 -- left side
c_shellsfromtable(MYSONGS.whiplash_bass, here, dir, mult)
here.z = old + 1 -- right side
c_shellsfromtable(MYSONGS.whiplash_bass, here, dir, mult)
```

> I set `mult` to be `5`, so all my notes are gonna be 5 times farther from each other now. 
> 
> Each song is different, so I recommend you find a tempo you like through trial and error! 
> 
> Speaking of trial and error...

# Removing and Counting Shell Bells

You may find yourself spawning in your song then immediately thinking "I need to change something real quick!". I know that happened to me a lot in creating this mod, so I made this simple function:

## `ShellsRemove()` and `ShellsCount()`
```LUA
-- Ease of use Fns

local function GetShard()
    local shard = "this shard"
    if TheWorld:HasTag("forest") then
        shard = "Surface"
    elseif TheWorld:HasTag("cave") then
        shard = "Caves"
    elseif TheWorld:HasTag("island") then
        shard = "Shipwrecked"
    elseif TheWorld:HasTag("volcano") then
        shard = "Volcano"
    end
    return string.upper(shard)
end

local shell = "singingshell_octave"
local function GetShellCount(ents, remove)
    local count = 0
    for _, entity in pairs(ents) do
        if entity.prefab == shell.."3" or entity.prefab == shell.."4" 
        or entity.prefab == shell.."5" then
            if remove then entity:Remove() end
            count = count + 1
        end
    end
    return count
end

-- Given integer `radius`, returns 2 values: `ents` table and `range` string
local invalid = "Radius input '%s'"
local function GetEnts(radius)
    local range
    if radius == nil then
        -- Return the Global Ents table with a nil range value
        return Ents, nil
    end

    if type(radius) ~= "number" then
        radius = tostring(radius)
        printf(invalid.." is not a number value!", radius)
        -- Invalid radius input, so return both nil to return the error 
        return nil, nil
    end
    
    local x,y,z = ThePlayer.Transform:GetWorldPosition()

    local ents = TheSim:FindEntities(x,y,z, radius)
    range = stringf("in a '%d' unit radius", radius)
    --[[ Radius is valid, so get entities in the given radius around the player
    Return local entities table and range number ]]
    return ents, range
end

local success = "%s - We found '%d' shell bells"
local function GetShells(radius, remove)
    local ents, range = GetEnts(radius)
    if ents == nil then
        return 
    end

    local shard = GetShard()
    local count = GetShellCount(ents, remove)

    local msg
    if range == nil then
        msg = stringf(success..".", shard, count)
    else
        msg = stringf(success.." %s.", shard, count, range)
    end

    if remove then
        msg = string.gsub(msg, "found", "removed")
    end

    printf(msg)
end

-- this command is very robust. be careful with how you use it!        
function ShellsRemove(radius)
    -- 2nd argument must be a boolean, see GetShells declaration above. 
    GetShells(radius, true)
end

function ShellsCount(radius)
    GetShells(radius)
end
```
> `printf` is a local function in my modmain. I just use it in a similar manner to print(string.format(fmt, ...)) and C's printf. It's very quick to type!

Basically if you call `ShellsRemove()` on its own, it'll remove every single shell bell in that shard! I have to stress this is a **very robust command**. I would really advise against doing this in a server where people use shell bells for stuff, be it for resources or decoration or anything. I haven't yet found a way to sort of "undo" a song, and I don't even know if it's possible.

You can also specify a number as the argument within `ShellsRemove()` so you can remove everything within a certain radius.

The same principle applies for `ShellsCount()`, just that instead of removing shells it just counts them.