# Installation
```shell
$ npm install -g brkfst-butter-cli
```


## Commands

|Command | Description| Flags|
|:-------|:-----------|:-----|
|[set](#set) | Set configuration key:value pairs| --key, --value|
|install | Installs butter in the current directory| --username, --password, --overwrite|
|create | Creates the specified <type>|--name, --group, --style, --dna|
|launch | Launch Butter and listen for changes||
|build | Build Butter||
|eject| Ejects the butter `~/dist/assets` directory to the specified <path>||
|page|Adds a link to the Butter > Pages Menu|--label, --url|

### set
The Butter CLI has a global config file that can be edited by specifying the key:value pairs you wish to update.

|Key | Value|
|:---|:-----|
|install| The url to the butter zip file used when using the `install` command|
|src| The Butter source directory used when compiling|
|theme| The current Butter theme directory|
 
```sh
$ butter set --key install --value "https://github.com/reykjavikingur/breakfast-butter/archive/develop.zip"
```

