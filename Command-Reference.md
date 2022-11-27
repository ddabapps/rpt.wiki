# Command Reference

> ⚠️⚠️ THIS WIKI IS BEING USED TO JOT DOWN IDEAS AT PRESENT. DON'T ASSUME ANYTHING IS FIXED. ⚠️⚠️ 

All predefined `@` commands are listed here.

> Command labelled ⛔ are not yet implemented.

## bool ⛔

Converts the parameter into a Boolean value, depending on the parameter's truthiness. Truthy and falsy values for different types are described on the [Data Types](https://github.com/delphidabbler/rpt/wiki/Data-types) page.

Parameter: the value to that is to be converted, _Any_ type.

Return type: _Boolean_

## ~~@config ⛔~~

~~Returns an object containing the program's configuration options.~~

~~Use filters to extract the required information.~~

~~Parameters: none~~

~~Return type: _Config_~~

## ~~@dquo ⛔~~

~~Returns a double quote character.~~

~~Used for inserting double quote characters into double quoted literal text.~~

~~Parameters: none~~

~~Return type: _Text_~~

## @echo ⛔

Returns the value of its sole parameter.

This command is used under the cover to process string literal and numeric sources in placeholders. It need not (but can) be called directly.

Parameters: value to be processed, any type

Return type: same type as parameter

For example the following placeholders:

```text
{{ 'example text' }}
{{ 42 }}
{{ 5.6 }}
```

are equivalent to

```text
{{ @echo < 'example text' }}
{{ @echo 42 }}
{{ @echo 5.6 }}
```

respectively.

## @false ⛔

Returns a _Boolean_ false value.

This command is useful in arguments whenever a _Boolean_ false value is required.

Parameters: none

Return type: _Boolean_

## @include ⛔

Returns the content of the file whose name is passed as a parameter. The included file may contain placeholders.

Parameters: file name, type _Text_.

Return type: _Text_

## @include-relative ⛔ 

Returns the content of the file whose name, relative to the project directory (see `@program-dir`), is passed as a parameter. The included file may contain placeholders.

Parameters: file name, type _Text_.

Return type: _Text_

## @in-file ⛔

Returns an object providing details about the input text file currently being processed.

Use filters to extract detailed file information.

> If input is being read from standard input rather than a file then a special object with default string `<stdin>` will be returned.

Parameters: none

Return type: _File_

## @install-dir ⛔

Returns an object describing the directory where _rpt_ is installed.

Use filters to extract detailed file information.

Parameters: none

Return type: _Directory_

## @now ⛔

Returns the date and time that _rpt_ was executed.

Use filters to format the date as required.

Parameters: none

Return type: _DateTime_

## @os ⛔

Returns an object giving information about the operating system on which the program is being run.

Use filters to extract various pieces of information, such as folder names, version data, etc.

The default string value is a description of the Windows version.

Parameters: none

Return type: _OS_

## @out-file ⛔

Returns an object providing details about the output file currently being processed.

Use filters to extract detailed file information.

> If input is being written to standard output rather than a file then a special object with default string `<stdout>` will be returned.

Parameters: none

Return type: _File_

## ~~@pc ⛔~~

~~Returns the text of the delimiter used to close a placeholder. By default this is `}}`.~~

~~This command is provided to enable text that matches a closing delimiter to be rendered in output without being interpreted as the end of a placeholder in the input.~~

~~Parameters: none~~

~~Return type: _Text_~~

## ~~@po ⛔~~

~~Returns the text of the delimiter used to open a placeholder. By default this is `{{`.~~

~~This command is provided to enable text that matches an opening delimiter to be rendered in output without being interpreted as the start of a placeholder in the input.~~

~~Parameters: none~~

~~Return type: _Text_~~

## @project-dir ⛔

Returns an object describing the project directory. Defaults to the directory from where any variables definition file was loaded, but can be overridden on the command line.

Use filters to extract detailed directory information.

Parameters: none

Return type: _Directory_

## ~~@squo ⛔~~

~~Returns a single quote character.~~

~~Used for inserting sjngle quote characters into single quoted literal text.~~

~~Parameters: none~~

~~Return type: _Text_~~

## @true ⛔

Returns a _Boolean_ true value.

This command is useful in arguments whenever a _Boolean_ true value is required.

Parameters: none

Return type: _Boolean_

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
