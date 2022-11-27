# Data Types

> ⚠️⚠️ THIS WIKI IS BEING USED TO JOT DOWN IDEAS AT PRESENT. DON'T ASSUME ANYTHING IS FIXED. ⚠️⚠️ 

All placeholders, variables, commands and filters return data of a given type.

The supported types are given in the following table. Each type has a default string representation.

| Type        | Description | Default string |
|-------------|-------------|----------------|
| _Text_      | Plain text strings | The text itself |
| _Int_       | 32 bit integer value | Integer as a base 10 string |
| _Float_     | Floating point number | Floating point value rendered to full precision. Very large or small values may use scientific notation. |
| _Boolean_   | Boolean value: values are specified using commands `@true` and `@false` | "1" for true and "0" for false |
| _DateTime_  | Representation of a date and time | The ISO standard date string |
| _File_      | Represents a file in the file system | Full path to the file |
| _Directory_ | Represents a directory in the file system | Full path to the directory |
| _URL_       | Represents a URL | Complete URL |
| _OS_        | Object describing the underlying operating system | OS version |
| ~~_Config_~~    | ~~Object giving access to program configuration~~ | ~~Empty string (there's no one sensible default)~~ |
| _Any_       | Wraps any of the other data types. | The default string of the wrapped data type. |
| _Null_      | A null object. Has no value or attributes. | Empty string. |

The pseudo type _Number_ is used in the documentation. It is used to mean either an _Int_ or a _Float_.

A placeholder itself has type _Text_ when rendered. Variables always return type _Text_. The return type of `@` commands varies according to the command. See the command reference for details. The input and output types of filters depend on the filter. See the filter reference for details.

Various cast filters are provided for converting from some types to others. In the absence of any conversion filter the last command, variable or filter in a placeholder is converted to _Text_ by its default text converter.
