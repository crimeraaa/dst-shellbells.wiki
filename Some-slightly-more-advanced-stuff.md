# The SectionsHelper file

The stuff I'm going to get into may be quite tricky to understand especially if you're unfamiliar with Lua or programming in general. 

I created a file called `sections_fns.lua` found under the `scripts/functions/` folder. It contains some helper functions that allow you to throw together your songs easier.

This file contains a table called `SectionsHelper` and returns that table. To use these functions, add a `require` line. Like so:

```Lua
local SectionsHelper = require("functions/sections_fns")
local data = {}
... -- You can now call all the functions stored within `SectionsHelper`! 
-- Just type the local variable `SectionsHelper.` and choose the name of the function.
return data

```

## `SectionsHelper.MakeSections(...)`

```Lua
SectionsHelper = {}
SectionsHelper.MakeSections = function(...)
    local rets = {}
    local final_song_tbl = {...}
    for _, section_tbl in pairs(final_song_tbl) do
        for i, note_tbl in ipairs(section_tbl) do
            table.insert(rets, note_tbl)
        end
    end
    return rets
end

... -- Omitted the other functions for brevity, they are mainly for debugging your song files

return SectionsHelper
```

One of the important functions in my opinion, is the `SectionsHelper.MakeSections(...)` function! It lets you input a variable number of tables to be arranged, in order, into your song! For example if you had multiple tables `INTRO`, `VERSE`, `CHORUS` and `BRIDGE`, you could do:

```Lua
local SectionsHelper = require("functions/sections_fns")
local data = {}
data.title = "Yellow Submarine"
data.transpose = 0

-- Pretend there's notes in these tables
local INTRO = {...}
local VERSE = {...}
local CHORUS = {...}
local BRIDGE = {...}

data.notes = SectionsHelper.MakeSections(INTRO, VERSE, CHORUS, VERSE, CHORUS, BRIDGE, VERSE)
return data
```

It simply takes all your inputs, throws them into an ordered table (functionally an array), then inserts each of those tables' subtables, in order, to a return table. 

The most powerful part of MakeSections is its ability to let you repeat certain parts without copy-pasting them yourself. If you're comfortable writing multiple tables and your song repeats sections, then I'd really recommend you use this!

There are also other functions that can help you figure out information about your song!

## `SectionsHelper.DumpSong(data)`

```Lua
SectionsHelper = {}

... -- The other functions have been omitted for brevity

local details = "Song: '%s',\tTransposition: %d semitones."
SectionsHelper.DumpSong = function(data)
    printf(details, data.title, data.transpose or 0)
    for i, tbl in ipairs(data.notes) do
        print("\ti: ", i, "Pitch:", tbl[1], "Time:", tbl.t)
    end
    print("")
end

... -- The other functions have been omitted for brevity

return SectionsHelper
```
> `printf` is a local function. It's just a shorthand for `print(string.format(fmt, ...))` and is named that way because of C's `printf`.

The `SectionsHelper.DumpSong(data)` function lets you pass in your entire `data` table and see how it compiled! The main purpose of this is to check if any values were not converted properly. It's best used with a local installation of Lua (5.1 and above), but you can also use the game itself to run the code. If you use the game, just check your `client_log.txt`.

## `SectionsHelper.EvaluateSection(section)`

```Lua
local PITCHES = require("functions/pitches")
local RHYTHMS = require("functions/rhythms")

SectionsHelper = {}

... -- The other functions have been omitted for brevity

local function ValueCheck(val, ref_tbl)
    if type(val) == "string" then
        val = ref_tbl[val]
        if not val then
            return nil
        end
    elseif type(val) ~= "number" then
        return nil
    end
    -- If ref_tbl[val] is valid or val was a number already, return it
    return val
end

-- Check a single input section if any of its values are invalid
local err_msg = "\tIndex %d: Invalid %s value '%s'!"
SectionsHelper.EvaluateSection = function(section)
    print("================ EVALUATING SECTION ================")
    local error_count = 0
    for i, note_tbl in ipairs(section) do
        local pitch = ValueCheck(note_tbl[1], PITCHES)
        if not pitch then
            pitch = tostring(note_tbl[1])
            printf(err_msg, i, "pitch", pitch)
            error_count = error_count + 1
        end

        local time = ValueCheck(note_tbl.t, RHYTHMS)
        if not time then
            time = tostring(note_tbl.t)
            printf(err_msg, i, "time", time)
            error_count = error_count + 1
        end
    end
    if error_count == 0 then
        print("\tAll values in this section are valid!")
    end
    print("================ DONE EVALUATING ================\n")
end

... -- The other functions have been omitted for brevity

return SectionsHelper
```

This one seems a bit more complicated but I assure you it's simple in execution! Given an input `section` (for example a table called `INTRO` with some note tables inside) or a `data.notes` table! 

The main use of this function is to check your string inputs. If you mis-typed anything or any of your values are beyond the scope I've accounted for, the function will let you know! Like the previous function, this is best used with a local installation of Lua. But again, you can also use the game itself. Actually, if your song file has typos, the mod will force the game to crash! It will provide you with information where it went wrong at least, although it can't tell you what 'section' it was!

## `SectionsHelper.EvaluateSong(...)`

```Lua
SectionsHelper = {}
... -- The other functions have been omitted for brevity

-- Check multiple input sections any of their values are invalid
SectionsHelper.EvaluateSong = function(...)
    local sections_tbl = {...}
    for _, indiv_section in ipairs(sections_tbl) do
        SectionsHelper.EvaluateSection(indiv_section)
    end
end

return SectionsHelper
```

Similar to `SectionsHelper.EvaluateSection`, this function does the exact same thing (because it literally calls EvaluateSection). But you can input a variable number of tables, just like in `SectionsHelper.MakeSections`, and it will evaluate each one of them in order! 
