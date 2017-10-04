## Requirements
* Linux 32/64 distro with glibc 2.15+
    * *Binaries are compiled on current Linux Mint*
* Windows Vista 32/64+
* Dat file for the system you want to filter roms from.
    * [Consoles](http://datomatic.no-intro.org/) (Recommend "parent/clone xml")
    * [Mame](http://www.progettosnaps.net/dats/)
* Rom manager
    * [ClrMamePro](https://mamedev.emulab.it/clrmamepro/)
    * [RomCenter](http://www.romcenter.com/) (4.x beta doesn't work with wine)
    * [Romulus](http://romulus.net63.net/)

## Setup

Download any of the following binaries to the directory of your choice:
* [Linux 64-Bit](https://github.com/rishooty/vrec-dat-filter/raw/master/dist/vrec)
* [Linux 32-Bit](https://github.com/rishooty/vrec-dat-filter/raw/master/dist/vrec32)
* [Windows 64-Bit](https://github.com/rishooty/vrec-dat-filter/raw/master/dist/vrec.exe)
* [Windows 32-Bit](https://github.com/rishooty/vrec-dat-filter/raw/master/dist/vrec32.exe)

That's it! You can test it real quick by running the following from terminal:

**Linux 64-Bit**
```
./vrec -h
```
**Linux 32-Bit**
```
./vrec32 -h
```
**Windows 64-Bit**
```
vrec.exe -h
```
**Windows 64-Bit**
```
vrec32.exe -h
```