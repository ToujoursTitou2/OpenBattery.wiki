Welcome to the OpenBattery wiki.

* [Compatibility](#Compatibility)
* [Requirements](#Requirements)
* [Verify](#Verify)
* [Installation](#Installation)
* [Commands](#Commands)

<!--#Compatiblity-->
# Compatibility
## this page lists all operating systems compatible with OpenBattery. By 'compatible' we mean that OpenBattery can find at least the required files just for it to be launch. Some features can be missing(contributions are welcome).

## Caption
:+1: : Work

:-1: : Dosn't Work(yet)

[?] : not tested



|       | Arch               | Debian 12          | openSUSE Tumbleweed |
|-------|--------------------|--------------------|---------------------|
| -h    | :+1:               | :+1:               | :+1:                |
| -c    | :+1:               | :+1:               | :+1:                |
| -s    | :+1:               | :+1:               | :+1:                |
| -ef   | :+1:               | :+1:               | :+1:                |
| -en   | :+1:               | :+1:               | :+1:                |
| -t    | :+1:               | :+1:               | :+1:                |
| -vn   | :+1:               | :+1:               | :+1:                |
| -ty   | :+1:               | :+1:               | :+1:                |
| -o    | :+1:               | :+1:               | :+1:                |
| -sn   | :+1:               | :+1:               | :+1:                |
| -bq   | :+1:               | :+1:               | :+1:                |
| -cc   | :+1:               | :+1:               | :+1:                |
| -m    | :+1:               | :+1:               | :+1:                |
| -mn   | :+1:               | :+1:               | :+1:                |
| -efd  | :+1:               | :-1:               | :+1:                |
| -vmd  | :+1:               | :+1:               | :+1:                |



### Arch
* battery -h : :+1: 
* battery -c : :+1:
* battery -s : :+1:
* battery -ef : :+1:
* battery -en : :+1:
* battery -t : :+1:
* battery -vn : :+1:
* battery -ty : :+1:
* battery -o : :+1:
* battery -sn : :+1:
* battery -bq : :+1:
* battery -cc : :+1:
* battery -m : :+1:
* battery -mn : :+1:
* battery -efd : :+1:  
* battery -vmd : :+1:

### Debian 12
* battery -h : :+1: 
* battery -c : :+1:
* battery -s : :+1:
* battery -ef : :+1:
* battery -en : :+1: 
* battery -t : :+1:
* battery -vn : :+1:
* battery -ty : :+1:
* battery -o : :+1:
* battery -sn : :+1:
* battery -bq : :+1:
* battery -cc : :+1:
* battery -m : :+1:
* battery -mn : :+1:  
* battery -efd : :-1: 
* battery -vmd : :+1:

### openSUSE Tumbleweed
* battery -h : :+1: 
* battery -c : :+1:
* battery -s : :+1:
* battery -ef : :+1:
* battery -en : :+1:
* battery -t : :+1:
* battery -vn : :+1:
* battery -ty : :+1:
* battery -o : :+1:
* battery -sn : :+1:
* battery -bq : :+1:
* battery -cc : :+1:
* battery -m : :+1:
* battery -mn : :+1: 
* battery -efd : :+1: 
* battery -vmd : :+1:


<!--Requirements-->
# Requirements
### This page contains all the prerequisites necessary to install and/or use OpenBattery
```
* GCC Compiler
* Make
* Unix-Like or GNU/Linux system
* root permission on your system
```


<!--Verify-->
# Verify
## This page explains how to verify the integrity of the tarball by making sure it has not been tampered with or corrupted.

### Requirements
```
sha256sum
OpenBattery-vX.X.tar.gz
sha256sum.txt
```

### Commands
```
sha256sum -c sha256sum.txt
```

### Expected result(if not, try again)
```
OpenBattery-vX.X.tar.gz: Success
```


<!--Installation-->
# Installation
### This page explains how to install OpenBattery.
```
git clone https://github.com/ToujoursTitou2/OpenBattery
cd OpenBattery
make
```


<!--Commands-->
# Commands
### This page lists OpenBattery commands.

* List of commands
```
battery -h
```
* Current battery charge level in percentage
```
battery -c
```
* Current state of the battery(charged, charging, discharging)
```
battery -s
```
* Total battery capacity
```
battery -ef
```
* Current battery capacity
```
battery -en
```
* Type of technology used by the battery(ex : Li-ion, Li-pol, NiCd, etc...)
```
battery -t
```
* Current battery voltage
```
battery -vn
```
* Battery adapter type
```
battery -ty
```
* Battery adapter is currently connected or not
```
battery -o
```
* Battery serial number
```
battery -sn
```
* Quantity of batteries present on the system
```
battery -bq
```
* Number of battery charge & discharge cycles
```
battery -cc
```
* Name of battery manufacturer
```
battery -m
```
* Battery model name
```
battery -mn
```
* Total battery design capacity
```
battery -efd
```
* Minimum voltage recommended by the manufacturer for optimal battery operation
```
battery -vmd
```