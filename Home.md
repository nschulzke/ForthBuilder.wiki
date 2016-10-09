Welcome to the ForthBuilder wiki!

This is a school project (of sorts) -- I'm building a Forth implementation for the LC-3 (since that happens to be the simple architecture we're studying in my class). I got sick and tired of hand-coding assembly without Macros, so this is a compiler of sorts for a Forth system.

I'm following along with these tutorials:
* http://www.annexia.org/_file/jonesforth.s.txt
* http://www.annexia.org/_file/jonesforth.f.txt

The principles work, but virtually none of the assembly code applies to the LC-3.

The goal will be to have the following flow:

1. Builder loads the base template file (written in assembly), which indicates where to put the primitives and dictionary
2. Builder loads and parses a file that contains the primitives, defined with simple markup and assembly
3. Builder puts the primitives (the actual assembly code) into the template file
4. Builder loads and parses a .forth file that contains a list of default colon-definitions written in Forth
5. Builder creates a starting dictionary including both primitives and initial colon-definitions, and inserts it into the template

Right now, step 4 is done, and steps 1, 2 and 3 and 5 are partially complete.

Next steps:
* Define (or find) a markup system that will work for the primitives.
* Build a parser for the assembly+markup
* Adapt the LC-3 assembly compiler I already built for Forth (not committed) to the new framework (it used JSR extensively instead of a true Forth dictionary, so that will be the biggest change).

I'm going to try to isolate all the compiling to a limited scope, so that it can more easily be adapted to other assemblers. I'll plan on having all the components represent the structures of the Forth implementation, with a single object that takes them all and puts out assembly code.