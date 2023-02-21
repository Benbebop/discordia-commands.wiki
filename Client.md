#### *extends [Client](https://github.com/SinisterRectus/Discordia/wiki/Client)*

For an explanation of Client see the [main discordia article](https://github.com/SinisterRectus/Discordia/wiki/Client). This is just documenting the expansions made by Discordia Commands.

## Properties

| Name | Type | Description |
|-|-|-|
| applicationCommands | [Cache](https://github.com/SinisterRectus/Discordia/wiki/Cache) | A Cache of all global commands available to the client. |

## Methods

### newSlashCommand(name, guild)

| Parameter | Type | Optional |
|-|-|:-:|
| name | string |  |
| guild | Guild-ID-Resolvable | ✔ |

Creates a slash command, if a guild is provided it will create the command under it. The name must be between 1 and 32 characters in length.

*This method always makes an HTTP request at the end of the event loop.*

**Returns:** [[Command]]

----

### newUserCommand(name, guild)

| Parameter | Type | Optional |
|-|-|:-:|
| name | string |  |
| guild | Guild-ID-Resolvable | ✔ |

Creates a user command, if a guild is provided it will create the command under it. The name must be between 1 and 32 characters in length.

*This method always makes an HTTP request at the end of the event loop.*

**Returns:** [[Command]]

----

### newMessageCommand(name, guild)

| Parameter | Type | Optional |
|-|-|:-:|
| name | string |  |
| guild | Guild-ID-Resolvable | ✔ |

Creates a message command, if a guild is provided it will create the command under it. The name must be between 1 and 32 characters in length.

*This method always makes an HTTP request at the end of the event loop.*

**Returns:** [[Command]]

----

### getCommand(id)

| Parameter | Type |
|-|-|
| id | Command-ID-Resolvable |

Gets a command object by ID. If the object is already cached, then the cached object will be returned; otherwise, an HTTP request is made.

*This method may make an HTTP request.*

**Returns:** [[Command]]