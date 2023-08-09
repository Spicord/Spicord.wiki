# JavaScript addons
## File Tree

```
Container
├── addon.json
├── data
│   └── config.yml
└── src
    └── index.js
```

| File | Type | Description |
| --- | --- | --- |
| Container | Zip Archive \| Folder | Contains all your addon files |
| addon.json | JSON File | Contains the addon information |
| data | Folder | Contains the configuration files |
| src | Folder | Contains the source files |

## Structure of "addon.json"

```json
{
    "id": "myaddon",
    "name": "MyAddon",
    "version": "1.0",
    "author": "Sheidy",
    "main": "src/index.js"
}
```

| Name | Description | Required |
| --- | --- | --- |
| id | The addon id, should be unique | yes |
| name | The addon name | no, def: id |
| version | The addon version | no, def: 'unknown' |
| author | The addon author | no, def: 'unknown' |
| main | The relative path to the main script file | yes |

The id should not contain spaces<br>
Avoid using CASE-letters in the id<br>
Avoid using spaces in the name<br>

## The addon container

The addon container can be a Zip file with the .sp or .zip extension, or a directory.
All the addon containers should be located into the 'addons' folder, for example:

- Spicord > addons > FileAddon.sp
- Spicord > addons > FolderAddon

## The configuration files

If your container is a file, the data directory will be extracted into the 'addons' directory and it will have the same name as your addon name, for example:

- Spicord > addons > FileAddon.sp
- Spicord > addons > FileAddon > config.yml

In case your container is not a file, the config files will remain in the 'data' folder, example:

- Spicord > addons > FolderAddon > data > config.yml

**Suggestion:** Develop your addon in a folder and distribute it as an .sp file, avoid using .zip or someone may think it needs to be extracted and then you will get messages like 'ur plugin dosnt work 1 star noob!!1' ...

## The main script

The Scripting engine uses CommonJS syntax, you will need to import the 'base-addon' module and export an instance of it, this is required to register your addon.

_This code works, just in case you want to test_
```js
const BaseAddon = require('base-addon')
const myAddon = new BaseAddon()

// code

module.exports = myAddon
```

## Modules

## `base-addon`

This module should only be used in your main script, you need to create an instance of it to access its methods

> **.on(String, Function)**<br>
This method allows you to listen to different bot events and commands, the first parameter is the event you want to listen to, and the second parameter is a callback function that will be called when the event occurs |

| Event | Parameter Types | Description |
| --- | --- | --- |
| ready | DiscordBot | Called when a bot loads this addon |
| shutdown | DiscordBot | Called when a bot that loaded this addon is getting shutdown by Spicord (also called when Spicord is being disabled) |
| disable | _none_ | Called when Spicord is being disabled by the server (eg. when the server is shutting down) |
| command: \<command> | DiscordBotCommand, String[] | Called when a command you introduced is received |

> **DiscordBot** and **DiscordBotCommand** are Java Objects.

Example usage:
```js
myAddon.on('ready' bot => {
    print('the bot ' + bot.getName() + ' is using me!')
})

myAddon.on('disable' () => {
    print('the server is going down!')
})

myAddon.on('command: sayhi', (cmd, args) => {
    cmd.reply('hi ' + cmd.getAuthorAsMention())
})
```
<br>

## `path`

This module is commonly used to resolve file paths, you dont need to create an instance to use its methods

> **.join(String...)**<br>
This method joins the given path segments using the system path delimiter and normalizes it

> **.normalize(String)**<br>
This method normalizes the given path resolving relative segments like '..' and '.'

Example usage:

```js
var path = require('path')
var configPath = path.join(__data, 'config.yml')
```

> You can look at the **org.spicord.script.module.Path** class to see all its methods.

<br>

## `server`
You can use this module to access the Server instance, this is the equivalent in java to **Server.getInstance()**

Example usage:

```js
var server = require('server')
var onlineCount = server.getOnlineCount()

server.dispatchCommand('broadcast Hello ' + onlineCount + ' players!')
```

> You can look at the **eu.mcdb.universal.ServerInterface** class to see all its methods.

<br>

## `spicord`
You can use this module to access the Spicord instance, this is the equivalent in java to **Spicord.getInstance()**

> You can look at the **org.spicord.Spicord** class to see all its methods.

<br>

## `yaml`
TODO
<br>

## `native`
This module provides you the ability to load .jar files at runtime.

Example usage:
```js
var native = require('native')
var path = require('path')
var jarPath = path.join(__dirname, 'lib', 'mylib.jar')

native.load(jarPath)

var MyLibMainClass = native.get('me.mylib.MyLibMain')
MyLibMainClass.someStaticMethod()

var mylibInstance = new MyLibMainClass()
mylibInstance.someMethod()
```

<br>

## `worker`
This module contains the implementation of the JS setInterval() and setTimeout() methods.
<br>

## `fs`
TODO

<br>

- 31/05/2020 - Sheidy