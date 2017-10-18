1. [Main](Usage#main)
2. [Scrape Only](Usage#scrape-only)
3. [Clean Only](Usage#clean-only)
4. [Directory Clean](Usage#directory-clean)
5. [Reddit Relevancy Filtering](Usage#reddit-relevancy-filtering) 

*Note: The examples of this tutorial will use the Linux 64-bit binary.* 

This program is divided into 4 separate functions. You specify which one you want to run with the first argument. For example:
```
usage: vrec [-h] {main,scrape,clean,dir-clean} ...

positional arguments:
  {main,scrape,clean,dir-clean}
    main
    scrape
    clean
    dir-clean
```

## Main, aka scrape 'n clean

The main functionality scrapes a v's page for recommended games, then uses those results to filter a dat to only those games. It does this by comparing each rom name in the dat file vs. each game name in the list of scraped results. The strings are loosely matched with an algorithm called fuzzy matching. If the fuzzy match fails to achieve 90% accuracy or more, the game is removed from the final dat file. This accuracy can be adjusted with the --accuracy option.

In terminal, run:
```
./vrec main NES,Famicom 'testDat/Nintendo - Nintendo Entertainment System (20170719-133541).dat'
```
```
./vrec main system dat-in
```

The name of the system you want to scrape for is the domain of that system's page. So in this example,
NES is derived from: http://vsrecommendedgames.wikia.com/wiki/NES. It can also be a comma separated list of subcategories for that same system. Famicom is a subcategory of NES for example, so to include Japanese games in your results the system argument would be: 'NES,Famicom'.

The second argument is the path of the datfile you want to process.

![Domain Example](https://github.com/rishooty/vrec-dat-filter/blob/master/photos/vrec-domain.png)

![Sub Example](https://github.com/rishooty/vrec-dat-filter/blob/master/photos/vrec-sub.png)

## Scrape Only

This function just scrapes a ".csv" from V's without running it against a dat file. In this case you'd only provide the system argument:
```
./vrec scrape NES,Famicom
```
```
./vrec scrape system
```

There's a custom output path option as well. It will generate
'listTemp.csv' in the project root by default.:
```
./vrec scrape NES,Famicom --csv-out='recommendedNES.csv'
```

![Listtemp.csv](https://github.com/rishooty/vrec-dat-filter/blob/master/photos/vrec-listtemp.png)

## Clean Only

This function just filters a dat file without scraping V's, but allows you to provide your own list of games to keep.
You can provide either a previously generated ".csv", or a newline delimited textfile list. If no file is provided, it will just use the most recently generated 'listTemp.csv' by default.

```
./vrec clean 'testDat/Nintendo - Nintendo Entertainment System (20170719-133541).dat' --csv-in='goodnesgames.txt'
```
```
./vrec clean dat-in --csv-in
```

The dat-in argument is the path to the dat file you want to process, just as in the main function, while the csv-in option is the path to the ".csv/.txt" list of games you'd like to keep.

![Example textfile](https://github.com/rishooty/vrec-dat-filter/blob/master/photos/vrec-txt.png)

## Directory Clean

This is a workaround for when you can't use a rom manager for any particular reason, such as mismatched dats. This is both an option for 'main' and 'clean only', as well as a standalone function.

This effectively performs the 'remove useless files' functionality of rom managers, but only on an exact name matching level. All it needs is a cleaned dat file and a directory to filter roms from. When a file is found that isn't in your cleaned dat file, it's sent to recycle bin
rather than deleted. Still, **be very careful with this command**. That being said, use a rom manager if at all possible.

As an option:
```
./vrec main NES,Famicom' 'testDat/Nintendo - Nintendo Entertainment System (20170719-133541).dat' --rm-from='roms/nes/'
```

```
./vrec clean 'testDat/Nintendo - Nintendo Entertainment System (20170719-133541).dat' --dat-out='goodnesgames.txt' --rm-from='roms/nes/'
```

As standalone:
```
./vrec dir-clean 'testDat/Nintendo - Nintendo Entertainment System (20170719-133541)clean.dat' 'roms/nes/'
```
```
./vrec dir-clean clean_dat rm_from
```
The clean_dat argument is the path to your already filtered dat, while the rm_from argument/option is the path you would like to delete non-matching files from.

## Reddit Relevancy Filtering

This feature is a secondary filtering method that checks to see if any of the games
have been discussed on Reddit recently. This functionality is available as an option in both 'main' and 'clean'.

```
./vrec main NES,Famicom' 'testDat/Nintendo - Nintendo Entertainment System (20170719-133541).dat' --reddit-filter='month'
```

```
./vrec clean 'testDat/Nintendo - Nintendo Entertainment System (20170719-133541).dat' --reddit-filter='month' --reddit_system='NES,Famicom'
```

This will check each game for discussions on Reddit within a given amount of time. If the game hasn't been discussed at all, it will be removed from the final list.
* --reddit-filter both enables the filter and specifies how far back to search for the game. It can be one of:  all, day, hour, month, week, year
* --reddit-system is an additional term that's tacked onto the search for better results, most likely the system name.
    * This defaults to the system argument for main (ex: 'NES, Famicom')
    * This defaults to ' video game' for clean.

The success of this varies greatly due to the abstract nature of searches. You don't need to specify a system in main, but you might come up with better results. For example, 'NES game' might be more accurate if you know a game is North American or European.