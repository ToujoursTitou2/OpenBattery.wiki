Welcome to the OpenBattery wiki.

* [Compatibility](#Compatibility)
* [Requirements](#Requirements)
* [Verify](#Verify)
* [Installation](#Installation)
* [Commands](#Commands)

<!--#Compatiblity-->
# Compatibility
## this section lists all tested operating systems compatible with OpenBattery. By 'compatible' we mean that OpenBattery can find at least the required files just for it to be launch. Some features can be missing(contributions are welcome).

## Caption
:+1: : Work

:-1: : Dosn't Work(yet)

[?] : not tested



|       | Arch               | Debian 12          | openSUSE Tumbleweed | Mint 21.3|
|-------|--------------------|--------------------|---------------------|-------|
| battery -h    | :+1:               | :+1:               | :+1:                |[?]|
| battery -c    | :+1:               | :+1:               | :+1:                |[?]|
| battery -s    | :+1:               | :+1:               | :+1:                |[?]|
| battery -ef   | :+1:               | :+1:               | :+1:                |[?]|
| battery -en   | :+1:               | :+1:               | :+1:                |[?]|
| battery -t    | :+1:               | :+1:               | :+1:                |[?]|
| battery -vn   | :+1:               | :+1:               | :+1:                |[?]|
| battery -ty   | :+1:               | :+1:               | :+1:                |[?]|
| battery -o    | :+1:               | :+1:               | :+1:                |[?]|
| battery -sn   | :+1:               | :+1:               | :+1:                |[?]|
| battery -bq   | :+1:               | :+1:               | :+1:                |[?]|
| battery -cc   | :+1:               | :+1:               | :+1:                |[?]|
| battery -m    | :+1:               | :+1:               | :+1:                |[?]|
| battery -mn   | :+1:               | :+1:               | :+1:                |[?]|
| battery -efd  | :+1:               | :+1:               | :+1:                |[?]|
| battery -vmd  | :+1:               | :+1:               | :+1:                |[?]|
| battery -v    | :+1:               | :+1:             | :+1:                  |[?]|


<!--Requirements-->
# Requirements
### This section contains all the prerequisites necessary to install and/or use OpenBattery
```
* GCC Compiler
* Make
* Tar
* Unix-Like or GNU/Linux system
* Root permission on your system
```


<!--Verify-->
# Verify
## This section explains how to verify the integrity of the tarball by making sure it has not been tampered with or corrupted.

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
### This section explains how to install OpenBattery.
```
tar -xvf OpenBattery-vX.X.tar.gz
cd OpenBattery
make
```


<!--Commands-->
# Commands
### This section lists OpenBattery commands.

| Commands       | Description                                                      |
|----------------|------------------------------------------------------------------|
| battery -h     | List of commands                                                 |
| battery -c     | Current battery charge level in percentage                       |
| battery -s     | Current state of the battery (charged, charging, discharging, etc...) |
| battery -ef    | Total battery capacity                                           |
| battery -en    | Current battery capacity                                         |
| battery -t     | Type of technology used by the battery (ex: Li-ion, Li-pol, NiCd, etc...) |
| battery -vn    | Current battery voltage                                          |
| battery -ty    | Battery adapter type                                             |
| battery -o     | Battery adapter is currently connected or not                    |
| battery -sn    | Battery serial number                                            |
| battery -bq    | Quantity of batteries present on the system                      |
| battery -cc    | Number of battery charge and discharge cycles                    |
| battery -m     | Name of battery manufacturer                                     |
| battery -mn    | Battery model name                                               |
| battery -efd   | Total battery design capacity                                    |
| battery -vmd   | Minimum voltage recommended by the manufacturer for optimal battery operation |
| battery -v     | OpenBattery current version

