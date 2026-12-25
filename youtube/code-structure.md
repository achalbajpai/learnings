# Code structure

## Get one ugly path working on the first day

Folder layouts, config parsers, and tidy interfaces can fill a week while the program still does nothing. Start with one thin path from input to output. For a song finder like Shazam, the first hour could be 30 lines that read a sound file and print one note. The first version of Git was about a thousand lines of plain C that saved files.

Source: [The Coding Gopher, "How to Build Insane Projects"](https://www.youtube.com/watch?v=K7YIZxdN1NM)

## Hide a lot of code behind a few functions

Split a project into a few large parts, and let other code call each one through a small set of functions. The part that runs code in a sandbox might offer only "create file" and "read file". You then know where a bug lives, and you can replace Docker with something else without touching the rest.

Source: [Manware, "How to Build Insane Projects WAY Above Your Skill Level"](https://www.youtube.com/watch?v=oK1jpwnsicA&t=120s)
