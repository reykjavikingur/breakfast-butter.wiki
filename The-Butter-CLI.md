# Installation
```shell
$ npm install -g brkfst-butter-cli
```


## Commands

|Command | Description| Flags|
|:-------|:--------|:---------------|
|[set](#set) | Set configuration key:value pairs| --key<br />--value|
|[install](#install) | Installs butter in the current directory|--username<br />--password<br />--overwrite|
|[create](#create) | Creates the specified [element] |--name<br />--group<br />--style<br />--dna|
|[launch](#launch) | Launch Butter and listen for changes||
|[build](#build) | Build toolkit assets for distribution ||
|[eject](#eject)| Runs the build command and ejects the toolkit assets directory to the specified [path]||
|[page](#page)|Adds a link to the `Butter > Pages Menu` | --label<br />--url |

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

### install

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

### create
|Parameter | Description |
|:---------|:------------|
| type | The element type to create: atom, molecule, organism, template, style, helper, catalyst |

The create command adds the necessary .html files for your new element with some starter code.

```sh
$ butter create atom
```

|Flag | Description |
|:----|:------------|
| --name | The element name (required) |
| --group | The menu group to add the element to | 
| --dna | The DNA Dependency tracking ID | 
| --style | The name of the supporting style sheet to create (optional) | 

```sh
$ butter create atom --name button-primary --group button --dna btn-primary --style
```

> When the `create` command executes, three things will happen:
1. A new `~/src/materials/` file will be created: `button-primary.html` with some starter code. 
2. A new `~/src/views/` file will be created: `button.html` with code that adds your element group to the Butter menu.
3. A new `~/src/assets/toolkit/styles/themes/default/` file will be created: `_button-primary.scss` and included in your theme's `_style.scss`. 

### launch 
The launch command builds the toolkit assets and runs a local instance of Butter. Changes to the toolkit files are watched and the browser is automatically reloaded. 

```sh
$ butter launch
```

> The default URL is: `http://localhost:3000`

### build
The build command prepares the toolkit assets for distribution and outputs them in the `~/dist` directory. 

```sh
$ butter build 
```

### eject 
|Parameter | Description |
|:---------|:------------|
| path | The output directory where the toolkit assets will be copied to |

The eject command builds the toolkit assets and outputs them to the specified [path]

```sh
$ butter eject "/Users/johndoe/development/my-project/assets"
```
> If the directory does not exist, it will be created. 

### page 
The page command adds a link to the `Butter > Page Menu`

| Parameter | Description |
|:----------|:------------|
| --label | The link text |
| --url | The link URL |

```sh
$ butter page --label "Home" --url "http://mysite.com/index.html"
```
