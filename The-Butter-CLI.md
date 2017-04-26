# Installation
```shell
$ npm install -g brkfst-butter-cli
```


## Commands

|Command | Description| Flags|
|:-------|:-----------|:-----|
|[set](#set) | Set configuration key:value pairs| --key, --value|
|[install](#install) | Installs butter in the current directory| --username, --password, --overwrite|
|[create](#create) | Creates the specified [element] |--name, --group, --style, --dna|
|[launch](#launch) | Launch Butter and listen for changes||
|[build](#build) | Build Butter||
|[eject](#eject)| Ejects the butter `~/dist/assets` directory to the specified <path>||
|[page](#page)|Adds a link to the Butter > Pages Menu|--label, --url|

### set
The Butter CLI has a global config file that can be edited by specifying the key:value pairs you wish to update.

|Key | Value|
|:---|:-----|
|install| The url to the butter zip file used when using the `install` command|
|theme| The current Butter theme directory|
 

#### Set Install URL
> The following command would update the install path to the `develop` branch instead of the default: `master` branch. Alternatively, if you have a custom version or forked version of Butter you would like to install from, you can specify the url to the .zip file. 
```sh
$ butter set --key install --value "https://github.com/reykjavikingur/breakfast-butter/archive/develop.zip"
```

#### Set Custom Theme
> The following command would update the theme config so that when new style sheets are created via the Butter-CLI, they are saved in the correct location.
```sh
$ butter set --key theme --value "my-theme" 
```

### Install

|Flag|Description|
|:---|:----------|
| --username | Basic auth username|
| --password | Basic auth password|
| --overwrite | Whether to clear overwrite the contents of install directory|

The install command will download Butter from the configured install URL and extract it's contents in the current directory. 

Specifying a `--username` and `--password` will create a .htpasswd file in the root directory. This will require any visitors to authenticate using the specified username and password before viewing any of the Butter Pages. 
```sh
$ butter install --username "johndoe" --password "F00b4rH4x0R" --overwrite
```
> If you do not specify the username or password you can skip the prompt input by pressing the enter/return key.