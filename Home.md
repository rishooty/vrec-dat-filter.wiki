# V's Recommended Dat Filter

This project was designed to solve a very niche problem for those who
aren't satisfied with the current state of building rom collections. 

As it stands one has two options: 
1. Obtain each rom you're interested in individually and slowly over time
2. Obtain complete romsets and sift through thousands of roms just to find or keep what you want.

So how does one optimize quality over quantity of roms in a short amount of time? 
For the most part this option hasn't existed. Until now.

V's Recommended Dat Filter is a set of python scripts and binaries that allow one to filter a dat file
to only the most likely desired games. It utilizes scrapy and [V's Recommended Wiki](http://vsrecommendedgames.wikia.com/wiki/) to get a list of
popular and highly recommended games for any platform, then creates a new dat file based on the results.
You can however, provide your own txt or csv lists as well.

For those feeling lazy, pre-cleaned and tweaked dats are provided [here](https://github.com/rishooty/vrec-dat-filter/tree/master/preMadeDats).