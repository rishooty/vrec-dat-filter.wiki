# V's Recommended Dat Filter

## What is it and what does it do?
V's Recommended Dat Filter is a set of python scripts and binaries that allow one to filter a dat file
to only the most likely desired games. It utilizes scrapy and [V's Recommended Wiki](http://vsrecommendedgames.wikia.com/wiki/) to get a list of
popular and highly recommended games for any platform, then creates a new dat file based on the results.
You can however, provide your own txt or csv lists as well.

## What is a dat file?
It's a fancy data file that contains all known games for a given system and romset. Rom managers use this data to perform their cleaning, fixing, and filtering operations on roms. Nearly all of them have the ability to remove files that don't exist in a given dat, which is how the files produced by this script should be used.

## Who is this for?
Any emulation enthusiast that finds the current state of building clean rom collections frustrating.

## I'm feeling lazy, got any pre-made dats?
Sure do, provided [here](https://github.com/rishooty/vrec-dat-filter/tree/master/preMadeDats).