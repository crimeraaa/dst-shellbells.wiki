# What the hell is this mod? What's the point of it?

This mod is intended to be used as a way for you to make your own Lua files that contain the song information you want to be turned into a long line of shell bells. You can then call your song files using `c_shellsfromtable(MYSONGS.songvariable, startpos, placementfn, spacing_multiplier)`.

I made this mod because the sample song file Klei provides us, while functional, is a pain to write! What I mean is the constant assigning of numbers to pitches and keeping track of the absolute distance from the starting point, for each and every note. This mod is meant to streamline a lot of those bits so you can focus on getting the correct pitches, rhythms, chords, voices and whatnot.

# I'd recommend the following before starting:

> 1. Having a basic grasp of syntax of the programming language Lua. 
> 
> 2. A Code Editor of some kind.
> 
> - I personally use Visual Studio Code. Other DST modders use Notepad++ or Sublime, those seem to be popular choices. As long as your code editor supports syntax highlighting for Lua, it should be fine!
> 
> 3. A basic understanding of some basic Western Music Theory concepts. 
> 
> - Rhythms
> 
> - Rhythmic syllable counting
> 
> - Scientific pitch notation
>
> - Time signatures
> 
> 4. (Optional) A soul.
>
> 5. Patience!
 
# The musical systems I'll be using

Just so we're on the same page, I'll say it now so we don't get confused which musical systems I'm talking about.

For the entirety of this mod I will be using the scientific pitch notation system. It uses Letter Names combined with the respective octave of the note, e.g. C4, B3, F#5 and so on. 

I will also be using the American way of naming note durations such as "whole note", "half note", "quarter note" and so on as that's what I know best. For British musicians, sorry but I don't immediately know the difference between a "semibreve" and a "crotchet" off the top of my head!

Lastly, I'd encourage you to use some sort of counting system. For this mod I personally use the system that is a mix of numbers and simple syllables. Like so:

>*"1 e and uh, 2 e and uh, 3 e and uh, 4 e and uh"* for 16th note subdivisions. 
> 
> I personally spell the above as *"1 e & a, 2 e & a, 3 e & a, 4 e & a".* 		
> 
> Triplets are *"1 & a, 2 & a, 3 & a, 4 & a"*. So on and so forth.

# Quick reference

The following are tables you can index ingame, provided the mod is enabled.

## `MYSONGS`

```Lua
MYSONGS - { template, jazzlick, ... }
```

This table contains all your compiled song files. The keys are the values stored in each `data.title` field.

## `STARTPOS`

```Lua
STARTPOS = {}
STARTPOS.PLAYER = function(num) 
    local player = AllPlayers[num] or ThePlayer
    local coords = {}
    coords.x, coords.y, coords.z = player.Transform:GetWorldPosition()
    return coords
end

-- Quickly create a table of coordinates with x y z as the keys!
STARTPOS.COORDS = function(x, y, z) 
    local coords = {}
    y = y or 0
    if x == nil or z == nil then 
        return nil 
    else
        coords.x, coords.y, coords.z = x, y, z 
        return coords
    end
end
```

This table contains functions that return a table of `x, y, z` coordinates. To use these functions, *invoke* or *call* them directly.

You can call `STARTPOS.PLAYER()` as is, without an input, and it will default to you. Input `num` must refer to a valid player number at the time the command is called. If the player number is invalid (that is, `nil`), then it will return your position instead. This is because of the `or` operator.

`STARTPOS.COORDS(x, y, z)` requires those 3 inputs that represent their respective coordinates. In general, you can simply set `y` to 0 or `nil` as DST does not make much use of evelvation.

## `PLACEMENT_FN`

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
PLACEMENT_FN = {
    N = MakeDirFn(-mult, mult),     NE = MakeDirFn(nil, -mult),
    E = MakeDirFn(-mult, -mult),    SE = MakeDirFn(mult, nil),
    S = MakeDirFn(mult, -mult),     SW = MakeDirFn(nil, mult),
    W = MakeDirFn(mult, mult),      NW = MakeDirFn(-mult, nil),
}

-- Extra keys in case you'd like

PLACEMENT_FN.NORTH = PLACEMENT_FN.N
PLACEMENT_FN.EAST = PLACEMENT_FN.E
PLACEMENT_FN.SOUTH = PLACEMENT_FN.S
PLACEMENT_FN.WEST = PLACEMENT_FN.W

PLACEMENT_FN.NORTHEAST = PLACEMENT_FN.NE
PLACEMENT_FN.SOUTHEAST = PLACEMENT_FN.SE
PLACEMENT_FN.SOUTHWEST = PLACEMENT_FN.SW
PLACEMENT_FN.NORTHWEST = PLACEMENT_FN.NW
```

This table contains functions that set the direction in which your song is spawned. The default is North West (`PLACEMENT_FN.NW` or `PLACEMENT_FN.NORTHWEST`)

Unlike the `STARTPOS` functions, you should not invoke or call them directly. Rather, pass the function as a variable.