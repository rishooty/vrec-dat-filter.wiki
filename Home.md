# V's Recommended Dat Filter

Welcome to the wiki, users and developers alike! You can navigate using the sidebar to the right.
_Note: Developer sections coming soon._

## What is it and what does it do?
It's a set of python binaries that allow one to filter a dat file
to only the most likely desired games. It utilizes scrapy and [V's Recommended Wiki](http://vsrecommendedgames.wikia.com/wiki/) to get a list of
popular and highly recommended games for any platform, then creates a new dat file based on the results.
You can however, provide your own ".txt" or ".csv" lists as well.

## Who is "V's" and why should I consider their game recommendations?
The proper name of the site is _/v/'s recommended games wiki_, so you might notice the slashes that denote it's 4chan origin. Despite all the bad publicity 4chan gets, it's not much worse than any other social media or forum. Each of them have their friendly sections, fun sections, and infamously toxic sections. 

/v/'s is their imageboard for discussing video games, which forms a pretty large community that extends it's reach to many other parts of the web. It's this very community that maintains a large and well respected wiki of recommended games for every system you can possibly imagine. Love it or hate it, it's more or less the only comprehensive source of recommended games.

## What is a dat file?
It's a fancy data file that contains all known games for a given system and romset. Rom managers use this data to perform their cleaning, fixing, and filtering operations on roms. Nearly all of them have the ability to remove files that don't exist in a given dat, which is how the files produced by this script should be used.

## Who is this for?
Any emulation enthusiast that finds the current state of building clean rom collections frustrating.

## I'm feeling lazy, got any pre-made dats?
Sure do, provided [here](https://github.com/rishooty/vrec-dat-filter/tree/master/preMadeDats).