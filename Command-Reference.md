# Command Reference

> ⚠️⚠️ Commands on this page are subject to change or removal. ⚠️⚠️ 

All predefined `@` commands are listed here.

> Commands with a ⛔ suffix are not yet implemented, those suffixed 🚧 are under development and those suffixed ❓🗑️ are being considered for removal. Commands with no suffix have been implemented _and_ tested, but note that even tested commands are subject to change.

## @array

Creates an array with an element for each parameter. Elements can have any type and do not have to be all the same type.

Parameters: zero or more parameters, type _Any_.

Output type: _Array_

Example arrays:

```text
Text array: {{ @array < "Lorem", "ipsum", "delor" }}
Int array with unset element: {{ @array < 1, 2, 3, {{ @null }}, 5, 6}}
File object array: {{ @array < {{ @construct < "File","c:\foo\bar.txt" }}, {{ @construct < "File","c:\alice\bob.txt" }} }}
Mixed array: {{ @array < "Alice", 42, "Bob", 56.6 }}
Empty array: {{ @array }}
```

The output of the above placeholders is:

```text
Text array: ["Lorem", "ipsum", "delor"]
Int array with unset element: [1, 2, 3, , 5, 6]
File object array: ["c:\foo\bar.txt", "c:\alice\bob.txt"]
Mixed array: ["Alice", 42, "Bob", 56.6]
Empty array: []
```

🗒 `@array < a,b,c` is a shorthand for `@construct "Array", a,b,c`

## @bool

Converts the parameter into a Boolean value, depending on the parameter's truthiness. Truthy and falsy values for different types are described on the [Data Types](https://github.com/delphidabbler/rpt/wiki/Data-types) page.

Parameter: the value to that is to be converted, _Any_ type.

Return type: _Boolean_

For example, consider the following code where `foo` is a variable:

```text
{{ bar := @bool < foo ; }}
```

`bar` will be set to `@true` if `foo` = `42` (i.e. truthy) while `bar` will be set to `@false` if `foo` = `0` (i.e. falsey).

🗒️ `{{ @bool < param }}` is shorthand for `{{ @construct < "Boolean",param }}`

## @concat

Returns a concatenation of all its parameters. Each parameter is converted to text using its data type's default text converter and is then appended to the text to be output. Parameters are processed from left to right, with the text value of the first parameter being the first text in the output.

Where only one parameter is provided it is converted to text and returned.

Note that `@concat` with one parameter differs from `@echo` in that `@echo` performs no type conversion while `@concat` converts the parameter to _Text_.

If any parameter is has type _Array_ then each element of the array is treated as a separate parameter. Nested arrays are recursed.

Parameters: one or more of _Any_ type.

Return type: _Text_

For example:

```text
{{ @concat < 42, {{ 'foo' > upcase }}, {{ @null }}, 56.9 }}
```

returns `42FOO56.9`. Note that `{{ @null }}` gets converted to an empty string and so has no effect on the output.

Another example that shows how arrays are treated:

```text
{{ @concat < 42, ['foo', 'bar', 56], 99 }}
```

is equivalent to:

```text
{{ @concat < 42, 'foo', 'bar', 56, 99 }}
```

which returns `42foobar5699`.

## @concat-sep ⛔

Returns a concatenation of all its parameters except the first. with each concatenated param separated by the text of the first parameter. Each concatenated parameter is converted to text using its data type's default text converter and is then appended to the text to be output. Parameters are processed from left to right, with the text value of the second parameter being the first text in the output.

Where only one parameter is given an any string is returned. Where two parameters are given the text value of the second parameter is returned.

Parameters:

1. Separator to use, type _Text_.
2. Zero or more parameters to be concatenated, each of type _Any_.

Return type: _Text_

For example:

```text
{{ @concat-sep < "|", 42, {{ 'foo' > upcase }}, {{ @null }}, 56.9 }}
```

returns `42|FOO||56.9`. Note that `{{ @null }}` gets converted to an empty string which is why there is an adjacent pair of pipe characters in the output.

Another example that shows how arrays are treated:

```text
{{ @concat-sep < ', ', 42, ['foo', 'bar', 56], 99 }}
```

is equivalent to:

```text
{{ @concat < ', ', 42, 'foo', 'bar', 56, 99 }}
```

which returns `42, foo, bar, 56, 99`.

## @construct ❓🗑️

Constructs and returns a new data object of a given type.

Parameters

1. The name of the type of object to be constructed. Must be the name of a supported type - see [Data Types](https://github.com/delphidabbler/rpt/wiki/Data-types) for a list. Case is ignored. Type _Text_.
2. Zero or more parameters to be passed to the constructor for the required data type. The number and type of parameters depends on the required object's data type.

Return type: the type of the object being constructed.

Examples

```text
{{ t := @construct < "Text", "Lorem ipsum" ; }}
{{ f := @construct < "File", "C:\alice\bob\clara.txt" ; }}
{{ d := @construct < "DateTime", 2023,02,10,13,34 ; }}
{{ t }} : {{ f > fs-name }} : {{ d | month-name }}
```

Outputs

```text
Lorem ipsum : clara.txt : February
```

🗒️ Notes

1. Using `@construct` to construct a _Text_ object as shown above is not strictly necessary since a literal string can simply be assigned to the variable, as in `{{ t := "Lorem ipsum"; }}`. However, behind the scenes _rpt_ translates the string literal assignment into a call to `@construct`. Other simple types, e.g. _Int_ and _Boolean_ can be easily constructed by direct assignment of a literal value, but more complex types, e.g. _File_ and _DateTime_, can only be constructed by calling `@construct`.

2. Some filters can also be used to construct complex objects on the fly. For example, the following placeholder creates a _Directory_ object:

        {{ d := "C:\alice\bob" > to-dir ; }}

## @datetime

Creates and returns a _DateTime_ value from the provided _Int_ parameters.

Parameters: seven _Int_ values, of which the last four are optional, as follows:

1. year (required). An _Int_ >= `1900`.
2. month (required). An _Int_ in the range [`1`..`12`].
3. day (required). An _Int_ in the range [`1`..`31`].
4. hour (optional: default is `0`). An _Int_ in the range [`0`..`23`].
5. minute (optional: default is `0`). An _Int_ in the range [`0`..`59`].
6. second (optional: default is `0`). An _Int_ in the range [`0`..`59`].
7. micro second (option: default is `0`). An _Int_ in the range [`0`..`999`].

If there is an error in conversion, if parameters are out of range or if any parameter is not _Int_ then _Null_ is returned.

Output type: _DateTime_ | _Null_ on error.

Examples:

```text
{{ @datetime < 2026, 4, 17, 14, 21, 59, 123 }}
{{ @datetime < 1959, 1, 3 }}
```

The output of the above placeholders is:

```text
2026-04-17T14:21:59.123Z
1959-01-03T00:00:00.000Z
```

🗒 `@datetime < a,b,c,d,e,f,g` is a shorthand for `@construct "Array", a,b,c,d,e,f,g`

## @directory

Creates and returns a _Directory_ value from the provided _Text_ parameter.

Parameters: Type is _Text_. The name of the directory as _Text_. The parameter is required. An empty string is permitted.  A fully specified path or a relative path are both permitted.

The directory separator character should be the correct one for the operating system, i.e. `\` on Windows and `/` on Linux.

> 🗒️ On Windows `/` is an alternative directory separator and can be specified instead of `\`. All occurrences of `/` will be replaced by `\`.
>
> 🗒️ On Linux `\` is a valid directory name character and is not an alternative for `/`, so `\` is not converted to `/`.
>
> ⚠️ When the directory name is specified as a string literal, `\` must be escaped, e.g. "\\foo\\bar".
>
> ⚠️ To include a `\` in a Linux directory name it must be escaped, i.e. `\\`. Therefore to include such a name in a string literal parameter `\\` need to be escaped again to `\\\\`.

If any error occurs then a _Null_ value is returned.

Return type: _Directory_ | _Null_.

Examples:

```text
Backslash separator: {{ @directory < "foo\\bar\\" }}
Forward slash separator: {{ @directory < "foo/bar/" }}
```

returns

```text
Backslash separator: foo\bar\
Forward slash separator: foo\bar\
```
on Windows and 

```text
Backslash separator: foo\bar\
Forward slash: foo/bar/
```

on Linux.

🗒 `@directory < "/foo/bar/"` is the equivalent of `@construct < "Directory", "/foo/bar/"`.

## @directory-sep

Returns the directory separator used by the operating system. This is `\` on Windows and `/` on Unix/Linux based systems.

Parameters: none

Return type: _Text_

In the following example directory `foo` and subdirectory `bar` are joined together into a relative path:

    {{ "foo" > append < {{ @directory-sep }} > append < "bar" }}

This placeholder resolves as `foo\bar` on Windows and `foo/bar` on Linux.

## @echo ⛔

Returns the value of its sole parameter.

This command is used under the cover to process string literal, numeric literal, variable and recursive placeholder sources in placeholders. It need not (but can) be called directly.

Parameters: value to be processed, any type

Return type: same type as parameter

For example the following placeholders:

```text
{{ 'example text' }}
{{ 42 }}
{{ 5.6 }}
{{ my_variable }}
{{ {{ @command > inner_filter }} > outer_filter }}
```

are equivalent to

```text
{{ @echo < 'example text' }}
{{ @echo < 42 }}
{{ @echo < 5.6 }}
{{ @echo < my_variable }}
{{ @echo < {{ @command > inner_filter }} > outer_filter }}
```

respectively.

## @env

Returns the value of an environment variable whose name is passed as a parameter. If the environment variable doesn't then an empty _Text_ value returned. If the name is empty or a the parameter is not _Text_ then a _Null_ value is returned.

Parameter: Name of the environment variable, type _Text_.

Return type: _Text_ or _Null_

## @false

Returns a _Boolean_ false value.

This command is useful in arguments whenever a _Boolean_ false value is required.

Parameters: none

Return type: _Boolean_

## @file

Creates and returns a _File_ value from the provided _Text_ parameter.

Parameters: Type is _Text_. The name of the file as _Text_. The parameter is required. An empty string is permitted. As simple file name, fully specified path or a relative path are all permitted.

Directory separator characters a adjusted to be correct for the underlying operating system, i.e. `\` or Windows or `/` on Linux.

If the file name includes directory separators, they should be the correct one for the operating system, i.e. `\` on Windows and `/` on Linux.

> 🗒️ On Windows `/` is an alternative separator and can be specified instead of `\`. All occurrences of `/` will be replaced by `\`.
>
> 🗒️ On Linux `\` is a valid file name character and is not an alternative for `/`, so `\` is not converted to `/`.
>
> ⚠️ When the file name is specified as a string literal, `\` must be escaped, e.g. "\\foo\\bar".
>
> ⚠️ To include a `\` in a Linux file name it must be escaped, i.e. `\\`. Therefore to include such a name in a string literal parameter `\\` need to be escaped again to `\\\\`.

If any error occurs then a _Null_ value is returned.

Return type: _File_ | _Null_.

Examples:

```text
Backslash separator: {{ @directory < "foo\\bar\\baz.txt" }}
Forward slash separator: {{ @directory < "foo/bar/baz.txt" }}
```

returns

```text
Backslash separator: foo\bar\baz.txt
Forward slash separator: foo\bar\baz.txt
```
on Windows and 

```text
Backslash separator: foo\bar\baz.txt
Forward slash: foo/bar/baz.txt
```

on Linux.

🗒 `@file < "/foo/bar/baz.txt"` is the equivalent of `@construct < "File", "/foo/bar/baz.txt"`.

## @if ⛔

Returns the value of the 2nd parameter if the 1st parameter is truthy or returns the 3rd parameter otherwise.

This command is equivalent to the `@unless` command with its first parameter logically negated.

Parameters:

1. parameter to test for truthiness, type _Any_.
2. parameter whose value is returned if parameter 1 is truthy, type _Any_.
3. parameter whose value is returned if parameter 1 is falsey, type _Any_. (May be omitted, in which case _Null_ is returned.)

Return type: _Any_ (The type is that of the returned parameter).

For example, given a variable `us-english`, the following placeholder outputs `color` if `us-english` is truthy or `colour` otherwise:

```text
{{ @if < us-english,'color','colour' }}
```

## @include ⛔

Returns the content of the file whose name or object is passed as a parameter. If the included file contains placeholders they are evaluated and resolved before `@include` returns.

Parameters: type _Text_ (file name) or _File_ object.

Return type: _Text_

## @include-relative ⛔

Returns the content of the file whose name, relative to the project directory, is passed as a parameter. If the included file contains placeholders they are evaluated and resolved before `@include-relative` returns.

Parameters: relative file name, type _Text_.

Return type: _Text_

🗒 `@include-relative` is effectively shorthand for:

    {{ file := @construct < "File", {{ @project-dir }}, rel-path ; }}
    {{ @include < file }}

where `rel-path` is the relative file name passed as a parameter.

## @in-file ⛔

Returns an object providing details about the input text file currently being processed.

Use filters to extract detailed file information.

If input is being read from standard input rather than a file then _Null_ will be returned.

Parameters: none

Return type: _File_ or _Null_

## @install-dir ⛔

Returns an object describing the directory where _rpt_ is installed.

Use filters to extract detailed file information.

Parameters: none

Return type: _Directory_

## @max 🚧

Returns the largest of all the command's parameters.

Parameters: one or more _Numeric_ parameters

Return type: _Int_ if all parameters are type _Int_ or _Float_ if at least one parameter is a _Float_.

Examples:

    {{ @max < 3, 5 }}
    {{ @max < 3.4, 2.3, 7.8, 1.6 }}
    {{ @max < 3, 4.2, 5 }}

Results:

    5
    7.8
    5.0

Note that, in the 3rd example, _Int_ `5` gets converted to a _Float_, because one parameter is a _Float_.

## @min 🚧

Returns the smallest of all the command's parameters.

Parameters: one or more _Numeric_ parameters

Return type: _Int_ if all parameters are type _Int_ or _Float_ if at least one parameter is a _Float_.

Examples:

    {{ @min < 3, 5 }}
    {{ @min < 3.4, 2.3, 7.8, 1.6 }}
    {{ @min < 3, 4.2, 5 }}

Results:

    3
    1.6
    3.0

Note that, in the 3rd example, _Int_ `3` gets converted to a _Float_, because one parameter is a _Float_.

## @newline

Returns the default newline character sequence for the operating system, i.e. `\r\n` for Windows and `\n` for Linux/Unix based systems.

Parameters: none

Return type: _Text_

The following example shows how to append the system newline to text:

    {{ "Lorem ipsum" > append < {{ @newline }} }}

This second example shows how to ensure all newlines in an included file are correct for the operating system:

    {{ @include < "c:\myfile.txt" > replace-newlines < {{ @newline }} }}

## @now

Returns the date and time that _rpt_ was executed as UTC.

Use filters to format the date as required.

Parameters: none

Return type: _DateTime_

## @null

Returns the null value.

The main use case for this command is for use in variable assignments to clear a variable's value, i.e to unset the variable.

Parameters: none

Return type: _Null_

Here is an example of unsetting variable `foo`:

```text
{{ foo := 42 ; }}
foo is {{ @if < {{ foo > is-null }}, "unset", foo }}
{{ foo := @null ; }}
foo is now {{ @if < {{ foo > is-null }}, "unset", foo }}
```

Assuming filter `is-null` returns true iff its input is _Null_, the above code renders as:

```text
foo is 42
foo is now unset
```

🗒️ `{{ @null }}` is shorthand for `{{ @construct < "Null" }}`

## @os

Returns an object giving information about the operating system on which the program is being run.

Use filters to extract various pieces of information, such as folder names, version data, etc.

The default string value is a description of the Windows version.

Parameters: none

Return type: _OS_

🗒️ `{{ @os }}` is shorthand for `{{ @construct < "OS" }}`

## @out-file ⛔

Returns an object providing details about the output file currently being processed.

Use filters to extract detailed file information.

If input is being written to standard output rather than a file then _Null_ will be returned.

Parameters: none

Return type: _File_ or _Null_

## @project-dir ⛔

Returns an object describing the project directory. Defaults to the directory from where any variables definition file was loaded, but can be overridden on the command line.

Use filters to extract detailed directory information.

Parameters: none

Return type: _Directory_

## @true

Returns a _Boolean_ true value.

This command is useful in arguments whenever a _Boolean_ true value is required.

Parameters: none

Return type: _Boolean_

## @unless ⛔

Returns the value of the 2nd or parameter unless the 1st parameter is truthy in which case the 3rd parameter is output.

This command is equivalent to the `@if` command with its first parameter logically negated.

Parameters:

1. parameter to test for truthiness, type _Any_.
2. parameter whose value is returned if parameter 1 is falsey, type _Any_.
3. parameter whose value is returned if parameter 1 is truthy, type _Any_. (May be omitted, in which case _Null_ is returned.)

Return type: _Any_ (Same type as returned parameter).

For example, given a variable `us-english`, the following placeholder outputs `colour` unless `us-english` is truthy in which case `color` is  output:

```text
{{ @unless < us-english,'colour','color' }}
```

## @var ⛔

Returns the value of the variable whose name is passed as a parameter.

This command is used under the cover to process variable names and need not (but can) be called directly. A variable name, say `myvar` is actually an alias for `@var < "myvar"`.

If the named variable does not exist then `@var` returns _Null_.

As an aside, this means that you can get the name of a variable from a placeholder by using:

```text
{{ @var < {{ alias }} }}
```

where `alias` is a variable whose value is the name of the variable we want! Of course `alias` could be passed through filters to get the desired name.

Parameters: name of variable of type _Text_

Return type: _Text_ or _Null_

## @version ⛔

Returns the version number of the program in the standard format used for [semantic versioning](https://semver.org/).

Parameters: none

Return type: _Text_

## @work-dir ⛔

Returns an object describing the program's working directory.

Use filters to extract detailed directory information.

Parameters: none

Return type: _Directory_
