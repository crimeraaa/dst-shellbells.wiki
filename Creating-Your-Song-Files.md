# Introduction

Finally, this nerd is done explaining some dumb nerd stuff! Let's get to the actual good part! 

But really I wanted to explain how the original note table was created so we can have an idea of why I'm doing things the way I do. It's also because what my mod is doing is really just taking your song file input and translating that to another table in the previous format which the game can spawn in! This mod is just a way for us to make more immediately readable music that doesn't require us to constantly translate numbers to pitches or the keep track of absolute time ourselves.

Let's start by creating a song file. I've already included a `template.lua` file under the `scripts/songs/My Songs/` folder. You can create a copy of that file. I'd recommend keep the original template around for future use and reference. For your copy, feel free to rename and edit it to whatever you like.

# Boilerplate Code

Let's say I'm creating a file under the `scripts/songs/My Songs/` folder called `thelick.lua`.

We'll start by declaring a local variable `data` and assigning an empty table to it. Then we'll create "keys" to represent different information of our song. Keys are important in LUA, because they're similar to indexes, but you can assign non-numeric values to them like strings! Anyway, these should be the format of your first few lines in your songfile:

```LUA
local data = {}
data.title = "thelick"
data.transpose = 0
data.notes =
{

}
return data
```

We created the empty table `data` and assigned several keys to it. `data.title` should be assigned to a string value which represents, well, the title of your song. This is actually meant to be a *variable* which you can call later on in the ingame console. So for your ease I'd recommend the following:

1. Do not use any special characters like dots `.` and hastags `#`.
2. Use underscores `_` instead of spaces.

The reason for the above is because later on, your song file is actually inserted into a global table called `mysongs` with the `data.title` value as the key for your song. The dots `.` and hastags `#` aren't wrong on their own, but you'll have to call your song with square brackets and specify the string! You can index that table to reach your song, assuming it compiled properly.

For example, later on I can call this song through `c_shellsfromtable(mysongs.thelick)`. 

If your `data.title` is, say `data.title = "#The Lick!"` then you can't call it through `c_shellsfromtable(mysongs.#The Lick!)` because LUA can't index a string with spaces/special characters like that, it'll result in an error if you do. If you do uses spaces and/or special characters, do this: `c_shellsfromtable(mysongs["#The Lick!])`. 

Both using the dot `.` and the square brackets `[]` to index the table `mysongs` are valid, but it may be a bit tricky knowing that the dot already assumes the key following it is a string. With the square brackets you have to explicitly put quotation marks `""` to tell the code that you're trying to index a key that's a string.


# Working with the new Note Tables
  
In general, under your `data.notes` table, you will be creating note tables within this scope to represent your notes with their associated duration. These are the "individual note tables". For example here are possible contents of `scripts/songs/My Songs/thelick.lua`

```LUA
local data = {}
data.title = "thelick"
data.transpose = 0
data.notes =
{
-- 1ST MEASURE
	--[[1]] { "D3", t = "1/8" },
	--[[&]] { "E3", t = "1/8" },

	--[[2]] { "F3", t = "1/8" },
	--[[&]] { "G3", t = "1/8" }, 

	--[[3]] { "E3", t = "1/4" }, 
	--[[&]] 

	--[[4]] { "C3", t = "1/8" }, 
	--[[&]] { "D3", t = "1/8" }, 
}
return data
```

> The comments `-- 1ST MEASURE` and all the rhythmic syllables like `--[[1]]` and `--[[&]]` are not needed, but I recommend you put them so you can keep track of your song in terms of measures (or however you like to call them). 
> 
> It helps to divide the workload and if you have an error or something you'd like to change, you can first determine which measure it came from then see which note under that measure you want to access.



## Pitch Values

The left value in each individual note table is the `"PITCH"` value. Instead of using good old numbers 37-72, we can use strings! In general all pitches from C3-B5 are accepted. You can actually use numbers and I'm (fairly) certain it will work fine. But I greatly prefer to strings as they communicate the relevant musical information to me much quicker and I haven't tested it enough, I also personally don't like using it just because of how unreadable it can be.

Should you use a string, make sure it contains the note's letter name along wwith its respective octave. This is the Scientific Pitch Notation system! I encourage you to read about it so this makes more sense. 

String `"C4"` will represent middle C, for example. string `"B3"` will represent the B natural right below Middle C. The octave number change for every new C. 

### In general the useable pitch values for shell bells are: 
      
```LUA
"C3", "D3", "E3", "F3", "G3", "A3", "B3", -- this octave is Low C, an octave below Middle C on the piano.
"C4", "D4", "E4", "F4", "G4", "A4", "B4", -- this octave is Middle C on the piano.
"C5", "D5", "E5", "F5", "G5", "A5", "B5", -- this octave is High C, an octave above Middle C on the piano.
```
   
### Accidentals

You can add 1 accidental for each note! The code will know that string `"Bb3"` and string `"A#3"` both refer to the note number 47. `"E#"`, `"Fb"`, `"B#"` and `"Cb"` are supported pitchnames, but double sharps (e.g. `##`), double flats (e.g. `bb`) and anything above those are not. 

> If there's enough demand I may add those, but as things are, even though I've arranged some strange music.
> 
> I very very rarely encounter double accidentals or more. This is just anecdotal of course so you may encounter them way more than I do.

> You can actually go outside this range, provided that your entire song file **does NOT have a total range of 3 octaves or more**. 
> That's where the `data.transpose` value comes in. 
> 
> It can accept a positive or negative number of semitones which well then be added to each pitch string's associated pitch number value, effectively transposing the whole song file. 
> 
> You can just set `0` for `data.transpose`, heck you can even outright omit it! If there's no `data.transpose` found at all, then the code just substitutes the number `0` in its place to indicate no transposition is occuring.



## Rhythmic Values

The right value in your individual note table is still the `t` value, but you can using a string to represent various durations! It contains the note's intended duration in terms of a fraction of a whole note.

### Basic Durations
   
```LUA
t = "4/4" -- whole note, 
t = "2/4" -- half, 
t = "1/4" -- quarter, 
t = "1/8" -- eighth, 
t = "1/16" -- sixteenth,
t = "1/32" -- thirty second,
t = "1/64" -- sixty fourth,
```

No values shorter that a "1/64" are supported, although I assigned some custom values representing various Time Signatures.
Of note are:

### Time Signature Durations

```LUA
t = "7/4" -- represents a whole bar in 7/4 time.
t = "5/4" -- represents a whole bar in 5/4 time.
t = "3/4" -- represents a whole bar in 3/4 time.

t = "12/8" -- represents a whole bar in 12/8 time.
t = "9/8" -- represents a whole bar in 9/8 time.
t = "6/8" -- represents a whole bar in 6/8 time.
t = "3/8" -- represents a whole bar in 3/8 time.
```

### Simplified breakdown of how t values are converted

Your song starts with an assumed distance of `0`. (in terms of DST distance units). Every duration string I accounted for represents a specific value which is then added on top of the assumed distance. The assumed distance updates with each and every Note Table.

The very first Note Table is always set to distance `0`. Every other Note Table's distance value is determined by this formula:

> (current distance) + (Previous Note Table's duration)

For example:

```LUA
{ "C4", t = "1/4" }, 
{ "D4", t = "1/8" }, 
{ "E4", t = "1/8" },
```

> Pitch `"C4"` is at distance `0`. 
> There is no Note Table before it, so it is set to 0 to be the start of the song's first measure.
> 
> Pitch `"D4"` is at distance `0.25`.
> The previous Note Table `"C4"` has duration 1/4 or 0.25, and distance right now is 0.
> So our new distance = previous duration 0.25 + distance of 0
> Our new distance for this note is 0.25, meaning:
> Pitch `"D4"` is a 1/4th duration away from the start.
> 
> Pitch `"E4"` is at distance `0.375`.
> The previous Note Table `"D4"` has duration 1/8 or 0.125, and distance right now is 0.25.
> So our new distance = previous duration 0.125 + distance of 0.25.
> Our new distance for this note is 0.375, meaning:
> Pitch `"E4"` is a 1/4th + 1/8th duration away from the start.

Technically you don't need to set the t value for the very last note to anything as it's never used, but I think it's good practice to keep track of all your notes' rhythms.

### Dotted Rhythms

Add an asterisk `*` after the last character in each duration string to represent dotted rhythms. 

For example:

```LUA
t = "1/4*" -- is a dotted quarter, 
t = "1/8*" -- is a dotted eighth.
```

and so on.

> You can do the same for double dotted notes, just use 2 asterisks `**` instead of 1 `*`. Triple dotted notes and above are not supported.

### Tuplets 

What about triplets and other tuplets? To do so, first enclose the number of the tuplet you'd like in brackets `[]` like so:

```LUA
t = "[3]1/4" is a triplet quarter note. 
-- this is especially useful in approximating music with a swing eighths feel!
```

Swung 8ths would look like this:

```LUA
t = "[3]1/4" -- this is the downbeat which will last for 2/3 of the triplet.
t = "[3]1/8" -- this is the upbeat which will last for 1/3 of the triplet.
```

> Triplets `[3]` up to Nonuplets `[9]` are supported for all the Basic Rhythms.

These next sections involve writing LUA tables. Please follow the examples' formatting carefully.



## Rests and Ties
    
The Basic Rhythms, even with all the Tuplets and Dotteds, still don't cover a lot of rhythmic possibilites! So to remedy that here's a way you can effectively create rests or tie a note's duration to be longer.

### Rests

```LUA
data.notes =
{
    { 0,    t = "1/8" }, 
    { "C4", t = "1/8" },
}
```

What did we just do? 
> For the first Note Table, set its PITCH value to number `0`or string `"0"`.
>This tells the code to ignore the pitch and not do anything with it.
>
> Pitch `0` is at distance `0` effectively.
>
> Pitch `"C4"` is 0.125. 
> So we got distance of `0` + previous duration `"1/8"` (or 0.125). `"C4"` is a 1/8th duration away from the start.

### Ties

It's a similar idea to Rests, but instead of putting the dummy note table BEFORE the note you want it to apply to, simply put the dummy note table AFTER!

```LUA
data.notes =
{
    { "C4", t = "1/4" }, 
    { 0,    t = "1/8" }, 
    { "D4", t = "1/8" }, 
}
```

What's going on here?

> Pitch `"C4"` is at distance `0` as it is the very first note table.
>
> Pitch `0` is at distance `0.25`.
> 
> Our current distance before this note was `0`.
> The previous Note Table's `"C4"` duration was `"1/4"`.
> Our new distance for this note is: current distance + previous duration
> = 0 + 0.25
> Meaning Pitch `0` is a 1/4th duration away from the start.
> 
> Pitch `"D4"` is at distance `0.375`.
> 
> Our current distance before this note was `0.25`.
> The previous Note Table's (which was pitch `0`) duration was `"1/8"`.
> Our new distance for this note is: current distance + previous duration
> = 0.25 + 0.125
> 
> Meaning Pitch `"D4"` is a 1/4th + 1/8th duration away from the start, or equivalent to a dotted 1/4th or `"1/4*"`! 
 
Of course in *this* case you could just use a `"1/4*"` duration. But this helps you achieve super specific durations! Like...

```LUA
data.notes =
{
    { "C4", t = "1/4" }, 
    { 0,    t = "1/16"}, 
    { "D4", t = "1/8*"}, 
}
```

We effectively turned pitch `"C4"` into a "1/4" + "1/16" duration, meaning the next nonzero pitch will be that duration away from pitch `"C4"`. In this case the next nonzero pitch is pitch `"D4"`, so it will be "1/4" + "1/16" duration away from pitch `"C4"`, or distance (0.25 + 0.0625, or 0.3125) away from the start. Why use this? Because no sane duration in Western Music Theory is in itself equivalent to 1/4 + 1/16th, thus we have to combine 2 basic durations to get that value. You could probably do something strange like a very obscure quarter tuplet for this, but at that point why *don't* you jut tie the note?

## Chords and/or Simultaneous Voices

More often than not you'll encounter music where multiple notes play at the same time. How do we achive this? To put it simply, for all the note tables EXCEPT THE LAST in the chord, set their t value to 0.Then for the last note, set its t value to whatever your need it.

For example:

```LUA
data.notes =
{
    { "E3", t = "1/8" },
    { "G#4",t = 0 },    { "B4", t = 0 },    { "E5", t = "1/8" }, 
    { "G#3",t = "1/8" },
    { "G#4",t = 0 },    { "B4", t = 0 },    { "E5", t = "1/8" }, 
    { "B3", t = "1/8" },
    { "G#4",t = 0 },    { "B4", t = 0 },    { "E5", t = "1/8" }, 
}
```

The E major chord consisting of `"G#4"`, `"B4"` and `"E5"` all play at the same time because the all the notes in the chord, except the `"E5"` as it is the last in the chord, have their t values set to 0. The `"E5"` itself has t value of `"1/8"`, making the next nonzero pitch value that distance away from this chord. It's rather confusing but I hope you get the hang of it! This is a quirk of how my code determines time values by indexing the *previous* note table's duration. Oh the things I do for readability...

# Declaring your song file

So you finally finished making your song files! Now what? There's one last step we need to take. Go to `scripts/songlist.lua` and open it. The first blocks of code will look like this (comments are not included in this sample, but there are in the original file):

```LUA
local songlist = {} 
local directory = {}
local dir = directory 

dir["My Songs"] = 
{
    "template",
    "jazzlick",
}
```

Assuming your song is located under the folder `scripts/songs/My Songs/`, simply declare your **filename** as a string. I have to stress again, you should use the **filename, not the `data.title` value inside of your file.** This is because if your `data.title` value is a different name than your filename, then you'll have to be careful which one to declare. In my example file `thelick.lua`, the `data.title` value is also set to `thelick` so no need to worry there. I can declare my file this way:

```LUA
local songlist = {} 
local directory = {}
local dir = directory 

dir["My Songs"] = 
{
    "template",
    "jazzlick",
    "thelick",	-- look mom! i did it!
}
```

No need for the `.lua` extension, as the game will later on think you're trying to call something like `thelick.lua.lua`. Although I added a little check in this same file to remove instances of `.lua` should any be found, so if you include it you'll still be fine!

After all this, assuming everything went well with no errors, you should be able to call your song ingame! If this file `scripts/songs/My Songs/thelick.lua` did exist, then I could call it with `c_shellsfromtable(mysongs.thelick)`!

### Declaring custom folders

What if you don't want to use the `My Songs` folder? What if you have a subfolder within `My Songs` or a subfolder within your new folder? It's not too hard! Just follow these instructions.

You'll have to declare a new string key under the `dir` table. Depending on where it's located, the name will differ. Let's say you created a folder called `Epic Tunes` under `scripts/songs`. You should have sometihng like this:

```LUA
local songlist = {} 
local directory = {}
local dir = directory 

dir["Epic Tunes"] =
{

}
```

Then you can declare whatever songs are inside the `Epic Tunes` folder inside the table of the same key!

What if your song files are located in a subfolder? First, identify the full path starting from the main `songs` folder. Let's say I created a folder `scripts/songs/My Songs/Rock/`. You can declare it like this:

```LUA
local songlist = {} 
local directory = {}
local dir = directory 

dir["My Songs/Rock"] =
{

}
```

Since I'm on Windows 10, my system actually uses back `\` slashes. Although I do know different systems may use the forward `/` slash. 

However, DST's code usually uses forward `/` slashes. Let's go with that just so everybody is on the same page. 

> This likely because LUA uses the back `\` slash as an escape character, 
> so if we wanted to use back slashes in strings for filepaths it would actually look like `My Songs\\Rock`.
>
> That's because we have to escape with the 1st back slash, then the character right after that is the actual back slash that will appear in the string.

I should also mention, if you made a typo or got the wrong folder/file name, the game WILL crash upon startup (assuming the mod is enabled then). Make sure you do this carefully!

> Just as an aside, the game actually checks filepaths with both slashes! 
> It'll check your file path with one kind of slash at first. 
> For example it will check the filepath using the forward `/` slash. 
> Then if it doesn't find any matching files with that slash, 
> it'll look in the same path but substitute the forward `/` slash with the back `\` slash. 



> For the curious, there's a bit of work done to allow error-proofing. Check it:
```LUA
for name, contents in pairs(directory) do
    for _, file in pairs(contents) do

        file = string.gsub(file, ".lua", "") -- error proofing just so folks get less headaches

        path = name.."/"..file

        if string.find(name, "/", -1) or string.find(name, "\\", -1) then   
            path = name..file -- accomodate if user appended any kind of slash at end of folder path
        end

        table.insert(songlist, path)
    end
end


for i,path in pairs(songlist) do
    local address = "songs/"..path 
    local invalid = address.." is missing a valid"
    --print("Checking "..address..".") 
    local songfile = require(address) 
    if songfile.title == nil or not (type(songfile.title) == "string") then
        print(invalid.." data.title value!") -- prevent valid songfiles with invalid values from flat out crashing us.
    elseif songfile.notes == nil or not (type(songfile.notes) == "table") then
        print(invalid.." data.notes table!") -- but keep compiling the rest of the songfiles.
    else
        --print(songfile.title.." is valid!")
        songlist[i] = songfile  -- overwrite this index so we can return table songlist directly
    end
end
```

