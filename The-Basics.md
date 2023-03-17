# Introduction: the `c_shellsfromtable` command

Let's start from the very top. What is this mod even going to be used in? How does the shell bell song file even originally work? 

Before we get into the meat and bones of my mod, let's first dig through the console command that sparked this idea in the first place. 

Defined in the base game's `scripts/consolecommands.lua`, calling it lets you spawn in shell bell songs. It goes as follows:

```LUA
c_shellsfromtable(song, startpos, placementfn, spacing_multiplier)
```

## The `song` parameter

> This page mainly focuses on the `song` parameter, as the other parameters are simply there to adjust how `song` is spawned in. I'll discuss the `startpos`, `placementfn` and `spacing_mult` near the very last pages as they're most relevant only when you're trying to spawn your song in.

Parameter `song` should be a LUA table, with many subtables inside. By default, if you don't input anything for this parameter, it will default to `notetable_dsmaintheme`. That's because of this line for the definition of `c_shellsfromtable`:

### How it works

```LUA

song = song or require("notetable_dsmaintheme")

```

This works thanks to how the `or` evaluation works. Basically, it checks 2 arguments. If the 1st one is `true` (that is, there *is* an input at all that is *not* `nil`) then it will return that one. In this case if you input literally any existing global variable, string, number or whatever under the `song` parameter, then the the 2nd variable `song` (the one being declared *inside of the command, which is technically different from the one you input*) will be set to that value.

> However, if the 1st argument is `nil` (either by inputting nothing or flat out typing `nil`), then the evalution will move on to the next argument. 
>
> The second argument is `require("notetable_dsmaintheme")`. 
> This is referring to the file of the same name, `notetable_dsmaintheme.lua` which returns its notes table upon being called with `require`. 
> Because it's an existing input, this argument will always return anything *but* `nil`.
> So this argument will always pass should this condition be reached, making the dsmaintheme the default song.

The next block of code is important. 

```LUA
if song == nil or type(song) ~= "table" then
	print("Error: Invalid 'notes' table")
	return false, "INVALID_NOTES_TABLE"
end
```

Basically if variable `song` is set to something, if `song` is set to a nonexistent global/local variable OR it's a valid global/local variable that isn't a table, then the command will print the error and stop there. This is important because it establishes two things: 

1. Our song file MUST be a LUA table. 
2. Our song file must be accessible within the global environment. 
 
DST Mods by default have their own separate environment, so mod global variables in a DST mod can't actually be accessed with the ingame console. This can be averted by explicitly declaring a variable to be GLOBAL within your mod, or setting the mod's environment to GLOBAL.

To explain how my mod works and why I made it, let's see what `notetable_dsmaintheme.lua` is all about! This is, in my opinion, very important to understand as it's how shell bell songs are created at all. Again, I'll discuss the other parameters much much later as I think this is most important right now.

### `notetable_dsmaintheme.lua`

```LUA
local notes =   -- create a table called notes.
{
	{ 44, t=0.048 },    -- subtable. the first value is ALWAYS a number which represents a pitch.
	{ 56, t=0.08 },     -- valid pitch values go from number 37-72, which represent pitches C3-B5. just 1 semitone under 3 octaves.
	{ 39, t=5.848 },    -- the second value is a "t" value, which represents distance away from the starting position.
	{ 63, t=5.808 },    -- treat the "t" value as being in reference to the game's distance units, every multiple of 1 is a wall unit,
	{ 44, t=11.528 },   -- and every multiple of 4 is a tile.
	{ 56, t=11.592 },
	{ 63, t=15.416 },
	{ 64, t=16.32 },
	{ 63, t=17.256 },
	{ 39, t=17.312 },
	{ 56, t=23.12 },
	{ 44, t=23.152 },
	{ 59, t=28.832 },
	{ 39, t=28.96 },
	{ 56, t=30.768 },
	{ 53, t=32.64 },
	{ 51, t=34.488 },
	{ 55, t=34.544 },
	{ 46, t=40.408 },
	{ 52, t=42.312 },
	{ 51, t=44.24 },
	{ 56, t=46.168 },
	{ 44, t=46.304 },
	{ 59, t=49.992 },
	{ 46, t=50.976 },
	{ 63, t=51.792 },
	{ 47, t=51.8 },
	{ 59, t=55.76 },
	{ 40, t=57.736 },
	{ 64, t=57.744 },
	{ 61, t=61.52 },
	{ 58, t=63.512 },
	{ 37, t=63.536 },
	{ 59, t=69.104 },
	{ 39, t=69.272 },
	{ 58, t=74.928 },
	{ 46, t=74.928 },
	{ 43, t=78.656 },
	{ 59, t=78.688 },
	{ 44, t=80.536 },
	{ 56, t=80.624 },
}
return notes    -- at the very end return the notes table. this is later called with `require("notetable_dsmaintheme)` for the default song parameter.
```

I added comments to try to explain what's going on, but let me explain it again here if it's not clear. The file starts out by creating a table called `notes`. Under the `notes` table, we have many more tables within its scope. Each of these tables, or as I prefer to call them "individual note tables", contain two things. 



# Number to Pitch Values

> Baritone    =   37-48, or C3-B3
>
> Alto        =   49-60, or C4-B4
>
> Soprano     =   61-72, or C5-B5

The first value each note table has is always a number value, which represents a particular pitch. Technically, pitch `C1` is number 1 and pitch `B2` is number 36, pitch `C6` is number 73. But because no shell bells are ever mapped to these sounds, any and all values outside of the range 37-72 should not be used. 



# The "t" values

The second value each note table has a `t = (number)` value. This actually represents distance away from the starting point, which is by default your cursor's position. It's a way to loosely map "time" for lack of better word. There is no standardization here and this file is actually quite confusing to me because I can't see a pattern in the values immediately. But I can tell you this tune is in 3/4 time, in the key of G Minor. 

To spawn `notetable_dsmaintheme`, simply type `c_shellsfromtable()` as is, in the console.

That's literally it! It will automatically spawn the song at your cursor's position in a straight line going in the North West compass direction.

