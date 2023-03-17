# What the hell is this mod? What's the point of it?

This mod is intended to be used as a way for you to make your own LUA files that contain the song information you want to be turned into a long line of shell bells. You can then call your song files using `c_shellsfromtable(mysongs.songvariable, startpos, placementfn, spacing_multiplier)`.

I made this mod because the sample song file Klei provides us, while functional, is a pain to write! What I mean is the constant assigning of numbers to pitches and keeping track of the absolute distance from the starting point, for each and every note. This mod is meant to streamline a lot of those bits so you can focus on getting the correct pitches, rhythms, chords, voices and whatnot.

# I'd recommend the following before starting:

> 1. Having a basic grasp of syntax of the programming language LUA. 
> 
> 2. A Code Editor of some kind.
> 
> - I personally use Visual Studio Code. Other DST modders use Notepad++ or Sublime, those seem to be popular choices. As long as your code editor supports syntax highlighting for LUA, it should be fine!
> 
> 3. A basic understanding of some basic Western Music Theory concepts. 
> 
> - Rhythms
> 
> - Rhythmic syllable counting
> 
> - Scientific pitch notation
> - Time signatures
> 
> 4. (Optional) A soul.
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