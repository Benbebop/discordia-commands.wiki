#### *extends [Container](https://github.com/SinisterRectus/Discordia/wiki/Container)*

Represents an option in a slash command.

*Instances of this class should not be constructed by users.*

## Properties Inherited From [Container](https://github.com/SinisterRectus/Discordia/wiki/Container)

| Name | Type | Description |
|-|-|-|
| client | [Client](https://github.com/SinisterRectus/Discordia/wiki/Client) | A shortcut to the client object to which this container is visible. |
| parent | [Container](https://github.com/SinisterRectus/Discordia/wiki/Container)/[Client](https://github.com/SinisterRectus/Discordia/wiki/Client) | The parent object of to which this container is a child. For example, the parent of a role is the guild in which the role exists. |

## Properties

| Name | Type | Description |
|-|-|-|
| command | [[Command]] | A shortcut to the command object to which this option is a part of. |
| name | string | The name of the option. This should be between 1 and 32 characters in length. |
| description | string | The command's description. Idk how long this should be, figure out yourself. |
| type | number | The option type. See the `applicationCommandOptionType` enumeration for a human-readable representation. |
| choices | nil | A table of all choices attached to this option. |
| options | table | A table of all options attached to this option. |
| minValue | nil/number | The minimum value this option can represent. |
| maxValue | nil/number | The maximum value this option can represent. |
| minLength | nil/number | The minimum length a string value of this option can be. |
| maxLength | nil/number | The maximum length a string value of this option can be. |
| required | boolean | Whether this option is required in order to run the command. |

## Methods Inherited From [Container](https://github.com/SinisterRectus/Discordia/wiki/Container)

### __eq()

Defines the behavior of the `==` operator. Allows containers to be directly compared according to their type and `__hash` return values.

**Returns:** boolean

----

### __tostring()

Defines the behavior of the `tostring` function. All containers follow the format `ClassName: hash`.

**Returns:** string