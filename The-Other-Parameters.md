# Introduction

Obviously simply spawning in your song directly isn't enough. It's incredibly likely the distances are too short, or it spawned in the wrong direction, or you want it to start at a very specific location. I have a few functions to accomodate for those.

For reference, this is what the command accepts again:

```LUA
c_shellsfromtable(song, startpos, placementfn, spacing_mult)	
```

# startpos

As its variable name suggests, startpos is the exact position when your song starts. If you don't input anything for it or flat out type `nil`, it'll default to your cursor's position. To declare a custom startpos you need a table with 3 values, each with the keys `x`, `y`, and `z`. Like:

```LUA
c_shellsfromtable(mysongs.thelick, { x = 90, y = 0, z = -300 })
```
	
The keys specifically must be x,y and z. I forgot why but that's just how it is. Generally your `y` value should be 0 as most of the game occurs on the same "elevation", for lack of better word. Instead of creating a coordinates table inside the function call, why don't we use a variable? The ingame console is basically a LUA compiler after all.

```LUA
local coords = { x = 90, y = 0, z = -300 }
c_shellsfromtable(mysongs.thelick, coords)
```
	
Nice and simple! This also has the added benefit of allowing you to call `coords` for the `startpos` of multiple songs at the same time, instead of manually writing the table over and over again.

## `PlayerPos(num)` and `Coords(x,y,z)`
But one little gripe I have is that I hate having to type the `x`, `y` and `z` keys manually! This is especially frustrating during testing when I was spawning a LOT of songs and had to determine the coordinates very frequently. So I created 2 functions that automatically returns a table with 3 values set to keys of `x`, `y` or `z`.

```LUA
function PlayerPos(num) -- if no input for player_num, it will default to you.
	local player = AllPlayers[num] or ThePlayer
	local coords = {}
	coords.x, coords.y, coords.z = player.Transform:GetWorldPosition()
	return coords
end

function Coords(x,y,z) -- quickly create a table of coordinates with x y z as the keys!
	local coords = {}
	y = y or 0
	if (x == nil or z == nil) then -- if no input for x or z, 
		return nil  -- startpos will default to the coordinates under your cursor.
	else
		coords.x, coords.y, coords.z = x,y,z 
		return coords
	end
end	
```
	
	
### `PlayerPos(num)`

The function `PlayerPos(num)` gets the position of a player and returns a table of those coordinates. The reason we can't just use `ThePlayer.Transform:GetWorldPosition` is because it just returns 3 numbers! 

If you did something like `local here = { ThePlayer.Transform:GetWorldPosition) }` then you'll have a table with keys 1, 2 and 3. That's where this function comes in. 

If you simply call `PlayerPos()` as is then it'll return a table of coordinates of **your** current position. This can be handy for spawning shell bell songs right on top of you. 

You can also call `PlayerPos(num)` where `num` is a player number of someone on the server. If you're confused, hit the `TAB` key while playing in a world to see which players are assigned to which numbers.

You can fine tune the coordinates by declaring a variable, then applying simple math operations to each key and overwriting that key. Like so:

```LUA
local here = PlayerPos()
here.x = here.x - 30
here.z = here.z + 15
```

Or you can even just declare a new value for them!

```LUA
local here = PlayerPos()
here.x = 100
here.z = -200	
```

### `Coords(x,y,z)`
The function `Coords(x,y,z)` allows for a very fine tuning of coordinates. It takes 3 inputs and assigns them each to the respective coordinate value and returns those coordinate values in a table with x,y,z keys. 

For example I can say `local here = Coords(90, 0, -300)` and `here` will automatically be a table with those 3 values set to `x`, `y` and `z` keys respecitvely! I can then call the local table `here` for the `startpos` parameter like so:

```LUA
local here = Coords(90, 0, -300)
c_shellsfromtable(mysongs.thelick, here)
```
	
Just like `PlayerPos()`, if you set a local variable which calls and runs this function you can manipulate the keys!

```LUA
local here = Coords(100, 0, 300)
here.x = here.x - 30
here.z = here.z + 15
```

Again, you can also just declare a new value for them.

```LUA
local here = Coords(100, 0, 300)
here.x = 150
here.z = -200
```

This is especially handy when you're spawning in multiple songs but you can to separate them a bit. For example here is what I did for my arrangement of "Whiplash":

```LUA
local here = Coords(400, 0, -326)	-- center line
local dir = NW
local mult = 5
c_shellsfromtable(mysongs.whiplash_melody, here, dir, mult)
here.z = -325 -- left side
c_shellsfromtable(mysongs.whiplash_bass, here, dir, mult)
here.z = -327 -- right side
c_shellsfromtable(mysongs.whiplash_bass, here, dir, mult)
```

> You may be confused about the `local dir = NW` and `local mult = 5`. I'm just about to get into that!

# placementfn

`placementfn` is a function that determines the way your shells are lined up. Here's how it's defined under `consolecommands.lua`:

```LUA
placementfn = placementfn or function(currentpos, multiplier)
	-- Default placementfn spawns shells in a straight line along world x
	return Vector3( currentpos.x - 1 * multiplier, 0, currentpos.z)
end
```

Basically it spawns a straight line in the North West compass direction by default. It takes the starting position and subtracts 1 from the `x` coordinate each time and returns those new coordinates.

I created a whole bunch of functions that you can call as variables for this so you have more options. N, NE, W, NW, E, SW, S, SE all the possible directions you can spawn a shell bell song, assuming you want to do so in a straight line. I didn't see the need for stuff like curved lines or the like, but there may be folks out there who want that.

## The Directional Functions 
```LUA
N = function(pos, mult)
	return Vector3(pos.x - 1 * mult, 0, pos.z + 1 * mult)
end

NE = function(pos, mult) 
	return Vector3(pos.x, 0, pos.z - 1 * mult)
end

W = function(pos, mult)
	return Vector3(pos.x + 1 * mult, 0, pos.z + 1 * mult)
end
NW = function(pos, mult) 
	return Vector3(pos.x - 1 * mult, 0, pos.z)
end

E = function(pos, mult)
	return Vector3(pos.x - 1 * mult, 0, pos.z - 1 * mult )
end

SW = function(pos, mult) 
	return Vector3(pos.x, 0, pos.z + 1 * mult)
end

S = function(pos, mult)
	return Vector3(pos.x + 1 * mult, 0, pos.z - 1 * mult)
end

SE = function(pos, mult) 
	return Vector3(pos.x + 1 * mult, 0, pos.z)
end
```
## How they work
Unlike the previous functions, you don't need to invoke the function using parentheses `()`! You can simply call it like this:

```LUA
local here = Coords(90, 0, -300)
c_shellsfromtable(mysongs.thelick, here, SE)
```

> This is because of how `placementfn`, whatever it was set to, is then set to take the `startpos` and `spacing_multiplier` values as inputs in the middle spawning in the shells within the definition of `c_shellsfromtable` .
```LUA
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
local here = Coords(400, 0, -326)	-- center line
local dir = NW
local mult = 5
c_shellsfromtable(mysongs.whiplash_melody, here, dir, mult)
here.z = -325 -- left side
c_shellsfromtable(mysongs.whiplash_bass, here, dir, mult)
here.z = -327 -- right side
c_shellsfromtable(mysongs.whiplash_bass, here, dir, mult)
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
local function GetShard()
    local shard = "this shard"
    if TheWorld:HasTag("forest") then
        shard = "Surface"
    elseif TheWorld:HasTag("caves") then
        shard = "Caves"
    elseif TheWorld:HasTag("island") then
        shard = "Shipwrecked"
    elseif TheWorld:HasTag("volcano") then
        shard = "Volcano"
    end
    return shard
end

local function GetShells(radius, remove)
    local ents = {}
    local range = ""

    if radius == nil then
        range = GetShard()
        ents = Ents
    else
        assert(type(radius) == "number", "Please input a NUMBER value!")
        range = "a "..radius.." unit radius"

        local x,y,z = ThePlayer.Transform:GetWorldPosition()
        ents = TheSim:FindEntities(x,y,z, radius)
    end

    local count = 0
    local shell = "singingshell_octave"
    for k,v in pairs(ents) do
        if (v.prefab == shell.."3") or (v.prefab == shell.."4") or (v.prefab == shell.."5") then
            if remove == true then
                v:Remove()
            end
            count = count + 1
        end
    end

    local msg = string.format("We have [%d] shell bells in %s.", count, range)

    if remove == true then
        msg = string.gsub(msg, "have", "removed")
    end

    print(msg)
    return
end

function ShellsRemove(radius)     -- this command is very robust. be careful with how you use it!        
    GetShells(radius, true)     -- 2nd argument must be a boolean, see GetShells declaration above.
end

function ShellsCount(radius)
    GetShells(radius)
end
```

Basically if you call `ShellsRemove()` on its own, it'll remove every single shell bell in that shard! I have to stress this is a **very robust command**. I would really advise against doing this in a server where people use shell bells for stuff, be it for resources or decoration or anything. I haven't yet found a way to sort of "undo" a song, and I don't even know if it's possible.

You can also specify a number as the argument within `ShellsRemove()` so you can remove everything within a certain radius.

The same principle applies for `ShellsCount()`, just that instead of removing shells it just counts them.