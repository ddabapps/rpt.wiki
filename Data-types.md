# Data Types

All placeholders, variables, commands and filters return data of a specific type. Each parameter passed to a command or filter has a data type.

The supported types are given in the following table. Each type has a default string representation and exposes a constructor that can be called using the `@construct` command.

All data types are immutable.

> 🗒️ Data types with a ⛔ suffix are not yet implemented, those suffixed 🚧 are under development and those suffixed ❓ are being considered for removal. Commands with no suffix have been implemented _and_ tested.
>
> ⚠️ Data types on this page are subject to change or removal.

| Type | Description | Default string | Literal Value♣ | Truthiness♦ | Constructor Parameters♥ |
|------|-------------|----------------|----------------|------------|--------------------------|
| _Text_ 🚧 | Plain text strings | The text itself | Default string as double quoted, escaped string | Always truthy | (1) String literal. (2) Instance of any data type: the default string is copied. |
| _Int_ 🚧 | 32 bit integer | The integer as a base 10 string | Default string | Always truthy. | Integer literal. |
| _Float_ 🚧 | Floating point number | The floating point value rendered to full precision. Very large or small values may use scientific notation. | Default string | Always truthy | (1) Floating point literal. (2) Integer literal or _Int_ instance. |
| _Boolean_ 🚧 | Boolean value: values are specified using commands `@true` and `@false` | "true" for `@true` and "false" for `@false` | Default string | `@true` is truthy, `@false` is falsy! | (1) `@true`, (2) `@false` (3) Instance of any data type: data type's truthiness is used. |
| _DateTime_ 🚧 | Representation of a date and time | The ISO standard date string | Default string as double quoted, escaped string | Always truthy | (1) Integer literal or _Int_ object parameters representing, in order, Year, Month, Day, Hour(⊙), Minute(⊙), Second(⊙), Millisecond(⊙). Parameters marked ⊙ are optional and default to 0. (2) string literal or _Text_ object containing valid [ISO 8601](https://en.m.wikipedia.org/wiki/ISO_8601) date. |
| _File_ 🚧 | Represents a file in the file system | Full path to the file | Default string as double quoted, escaped string | Always truthy | (1) String literal or _Text_ object containing full or relative path to the file. (2) _Directory_ object specifying file's directory, followed by string literal or _Text_ object containing file name. 🗒 Either `\` or `/` can be used as path separators: the correct separator for the OS will be substituted automatically. |
| _Directory_ 🚧 | Represents a directory in the file system | Full path to the directory | Default string as double quoted, escaped string | Always truthy | String literal or _Text_ object containing full or relative directory path. 🗒 Either `\` or `/` can be used as path separators: the correct separator for the OS will be substituted automatically. |
| _URL_ ⛔ | Represents a URL | Complete URL | Default string as double quoted, escaped string | Always truthy | String literal or _Text_ object containing complete URL. 🗒 Any illegal characters in the parameter will be correctly URL encoded. |
| _Array_ 🚧 | Array of values of a any type. _Null_ elements represent unset values. 🗒 Although elements can have type _OS_, there is no point since all _OS_ values are the same.  | Concatenation, comma separated, of the literal values of the array elements, surrounded by square brackets | Default string | Always truthy. | A parameter, of _Any_ type, for each array element. |
| _OS_ 🚧 | Object describing the underlying operating system | OS Details | none | Always truthy | None. |
| _Null_ 🚧 | A null object. Has no value or attributes. | Empty string. | none | Always falsy | None. |
| _Error_ ⛔ | An object that is used to represent an error when parsing placeholders. | Error message | Default string as double quoted, escaped string | Always truthy | A message string. |

♣ Literal value is the string representation of the value used for that type when writing out an Array default string.

♦ Truthiness conforms to the [Liquid definition](https://shopify.github.io/liquid/basics/truthy-and-falsy/).

♥ In addition to the constructor parameters listed in the table above, all data types have a copy constructor that takes an instance of the data type and creates a copy of it.

⚠️ The _OS_ and _Null_ data types are singletons, i.e. only one instance of each object exists. The first time their constructor are called the singleton object is constructed. Any subsequent calls to the constructors simply returns the existing instance. 

🗒️ The pseudo types _Any_ and _Number_ are used in this documentation. _Any_ used to mean that any of the above types can be used. _Numeric_ is used to mean either an _Int_ or a _Float_.

A placeholder itself has the type of the output of the last filter, or of the source if there are no filters, or _Null_ if the `;` output suppression operator was used. When a top level placeholder is rendered the data it returns is converted to text using the data type's default string representation.

Variables take the type of the value assigned to them.

The return type of `@` commands varies according to the command. See the [command reference](https://github.com/delphidabbler/rpt/wiki/Command-Reference) for details.

The input and output types of filters depend on the filter. See the [filter reference](https://github.com/delphidabbler/rpt/wiki/Filter-Reference) for details.

Various cast filters are provided for converting from some types to others.
