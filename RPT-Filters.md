# _rpt_ Filters

> **⚠️⚠️ Filters on this page are subject to change or removal. ⚠️⚠️**

⚒️  _**MORE TO COME: Check back later**_

The filters listed on this page are unique to _rpt_, they are not copies of Liquid filters.

> 🗒️ Filters with a ⛔ suffix are not yet implemented, those suffixed 🚧 are under development and those suffixed ❓ are being considered for removal. Commands with no suffix have been implemented _and_ tested.
>
> ⚠️ Filters on this page are subject to change or removal.

🗒️ All filters output a _Null_ value if any error occurs or if any their input or parameters have the wrong type.

## Mathematical Filters

| Filter              | Parameters | Input Type | Output Type | Notes |
|---------------------|------------|------------|-------------|-------|
| `div` 🚧              | _Int_ | _Int_ | _Int_ | Returns the input divided by the parameter using integer division. The parameter must not be zero. |
| `divide` ⛔           | _Numeric_ | _Numeric_ | _Float_ | Returns the input divided by the parameter using floating point division. The parameter must not be zero. |
| `mod` ⛔              | _Int_ | _Int_ | _Int_ | Returns the remainder after dividing the input by the parameter using integer division. The parameter must not be zero. |
| `clamp` 🚧            | (min) _Numeric_, (max) _Numeric_ | _Numeric_ | _Numeric_ | Clamps the input value between (min) and (max). If input is less than (min) then (min) is returned. If input is greater than (max) then (max) is returned. Otherwise input is returned. If all of input, (min) and (max) are type _Int_ then output is also _Int_, otherwise output has type _Float_. |

> **NOTE:** `div` and `divide` are both subtlety different to the Liquid [`divided_by`](https://github.com/delphidabbler/rpt/wiki/Liquid-Filters#divided_by) filter. Similarly `mod` differs from the Liquid [`modulo`](https://github.com/delphidabbler/rpt/wiki/Liquid-Filters#modulo) filter.

## Text Filters

| Filter | Parameters | Input Type | Output Type | Notes |
|--------|------------|------------|-------------|-------|
| `capitalize-first` ⛔ | none | _Text_ | _Text_ | Makes the first character of the input text string capitalized and outputs the result. Leaves the rest of the input unchanged. See also the similar, but different, Liquid [`capitalize`](https://github.com/delphidabbler/rpt/wiki/Liquid-Filters#capitalize) filter. |
| `newline-chars` ⛔ | none | _Text_ | _Text_ | Detects type of newline character(s) used in input text, if any, and writes them to output. First newline found is assumed to be used consistently throughout text. Return value can be any of `\n`, `\r`, `\r\n` or, if text doesn't contain a newline, an empty string. |
| `replace-newlines` ⛔ | _Text_ | _Text_ | _Text_ | Replaces all newline character(s) in input text with text passed in parameter. Newlines of form LF, CR & CRLF are all replaced. E.g. to standardise on Windows CRLF new lines set parameter to `"\r\n"`. |
| `fixup-newlines` ⛔ | none | _Text_| _Text_ | Replaces all newline sequences in the input text with the correct newline for the operating system, i.e. `\r\n` in Windows or `\n` on Unix/Linux based systems. |
| `fixup-file-paths` ⛔ | none | _Text_ | _Text_ | Replaces all file path separators in the input with the correct separators for the operating system, i.e. `\` on Windows or `/` on Unix/Linux based systems. |
| `reverse-str` ⛔ | none | _Text_ | _Text_ | Reverses text read from input. |

## Date Filters

| Filter              | Parameters | Input Type | Output Type | Notes |
|---------------------|------------|------------|-------------|-------|
| `year` ⛔             | none       | _DateTime_   | _Int_         | Year number. |
| `month` ⛔            | none       | _DateTime_   | _Int_         | Month number within year (1..12). |
| `day` ⛔              | none       | _DateTime_   | _Int_         | Day of month (1..31). |
| `hour` ⛔             | none       | _DateTime_   | _Int_         | Hour of day (1..24). |
| `minute` ⛔           | none       | _DateTime_   | _Int_         | Minute of hour (0..59). |
| `second` ⛔           | none       | _DateTime_   | _Int_         | Second of minute (0..59). |
| `millis` ⛔           | none       | _DateTime_   | _Int_         | Millisecond of minute (0..999). |
| `day-of-week` ⛔      | none       | _DateTime_   | _Int_         | Day of week (1..7) per [ISO 8601](https://en.m.wikipedia.org/wiki/ISO_8601). |
| `day-of-year` ⛔      | none       | _DateTime_   | _Int_         | Day of year per [ISO 8601](https://en.m.wikipedia.org/wiki/ISO_8601). |
| `week-of-year` ⛔     | none       | _DateTime_   | _Int_         | Week of year per [ISO 8601](https://en.m.wikipedia.org/wiki/ISO_8601). |
| `month-name` ⛔       | none       | _DateTime_   | _Text_        | Full name of month in current locale. |
| `month-abbrev` ⛔     | none       | _DateTime_   | _Text_        | Abbreviated name of month in current locale. |
| `day-name` ⛔         | none       | _DateTime_   | _Text_        | Full name of day of week in current locale. |
| `day-abbrev` ⛔       | none       | _DateTime_   | _Text_        | Abbreviated name of day of week in current locale. |
| `iso-datetime` ⛔     | _Boolean_    | _DateTime_   | _Text_        | Date and time value in [ISO 8601](https://en.m.wikipedia.org/wiki/ISO_8601) format. If the parameter is `@true` then date is in UTC format, else date is in local time for the current locale. The UTC form of this function is the _DateTime_ default string. |
| `am-pm` ⛔            | none       | _DateTime_   | _Text_         | AM or PM indicator in current locale. |
| `time-am-pm` ⛔       | none       | _DateTime_   | _Text_         | Time rendered using 12 hr clock with AM or PM indicator in current locale. |
| `utc-to-local` ⛔     | none       | _DateTime_   | _DateTime_     | Converts a _DateTime_ in UTC to a local _DateTime_ in the current locale. |
| `local-to-utc` ⛔     | none       | _DateTime_   | _DateTime_     | Converts a local _DateTime_ in the current locale to a _DateTime_ in UTC. |
| `era` ⛔              | none       | _DateTime_   | _Int_          | Era number. |
| `era-name` ⛔         | none       | _DateTime_   | _Text_         | Full name of era. |
| `era-abbrev` ⛔       | none       | _DateTime_   | _Text_         | Abbreviated name of era. |
| `inc-day` ⛔          | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of days specified by parameter. |
| `inc-hour` ⛔         | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of hours specified by parameter. |
| `inc-millis` ⛔       | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of milliseconds specified by parameter. |
| `inc-minute` ⛔       | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of minutes specified by parameter. |
| `inc-month` ⛔        | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of months specified by parameter. |
| `inc-second` ⛔       | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of seconds specified by parameter. |
| `inc-week` ⛔         | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of weeks specified by parameter. |
| `inc-year` ⛔         | _Int_        | _DateTime_   | _DateTime_     | Outputs date from input shifted by number of years specified by parameter. |

## Formatting Filters

| Filter              | Parameters | Input Type | Output Type | Notes |
|---------------------|------------|------------|-------------|-------|
| `pad-left` ⛔         | (x) _Int_, (y) _Text_ | _Text_    | _Text_        | Pads the input text on the left to a maximum width of (x) characters. The text is padded with text (y), which should normally be a single character. |
| `pad-right` ⛔        | (x) _Int_, (y) _Text_ | _Text_    | _Text_        | Pads the input text on the right to a maximum width of (x) characters. The text is padded with text (y), which should normally be a single character. |
| `fmt-float` ⛔        | (x) _Text_ | _Float_ | _Text_ | Formats the input float per format string (x). The format string is the same as that used by the [Delphi Pascal Format function](https://docwiki.embarcadero.com/Libraries/Alexandria/en/System.SysUtils.Format), except that only the `e`, `f`, `g`, `m` & `n` value types may be used. |
| `fmt-date` ⛔         | (x) _Text_       | _DateTime_   | _Text_         | Formats date on input according to format string (x). The format string is the same as that used by the [Delphi Pascal DateTimeToString function](https://docwiki.embarcadero.com/Libraries/Sydney/en/System.SysUtils.DateTimeToString). |
| `int-to-hex` ⛔       | (x) _Int_        | _Int_        | _Text_         | Converts input _Int_ to hexadecimal format, with the minimum number of digits specified by (x). Values that are shorter than (x) are left padded with zeros. |

## Type Conversion & Checking Filters

| Filter              | Parameters | Input Type | Output Type | Notes |
|---------------------|------------|------------|-------------|-------|
| `parse-int` ⛔        | none       | _Text_    | _Int_ | Parses the input _Text_ as an _Int_. |
| `parse-float` ⛔      | none       | _Text_ or _Int_ | _Float_ | Parses the input as a _Float_. _Text_ input is converted a _Float_ if possible, otherwise the conversion fails. _Int_ values always converted. |
| `parse-date` ⛔       | none       | _Text_    | _DateTime_ | Parses the input _Text_ as a _DateTime_ value. If the input is not recognised as a date then the conversion fails. |
| `parse-bool` ⛔       | none       | _Any_        | _Boolean_ | Returns the truthiness of the input. |
| `int-to-float` ⛔     | none       | _Int_        | _Float_ | Converts the input _Int_ to a _Float_. | 
| `hex-to-int` ⛔       | none       | _Text_       | _Int_ | Converts the input hexadecimal _Text_ into an integer. If the input is not a valid hex then the conversion fails. |
| `to-string` ⛔        | none       | _Any_        | _Text_ | Converts any type to _Text_ in the default format for the type. |
| `to-file` ⛔          | none       | _Text_       | _File_ | Converts the input _Text_ value to a _File_ object, providing the input is a valid file path. |
| `to-dir` ⛔           | none       | _Text_       | _Directory_ | Converts the input _Text_ value to a _Directory_ object, providing the input is a valid directory path. |
| `null` ⛔             | none       | _Any_        | _Null_ | Returns a _Null_ value regardless of input. The main use case is to optionally return a _Null_ value from one branch of an `@if` or `@unless` command. Note: to unconditionally return a _Null_ vaalue from a placeholder use the `;` operator instead of this filter. |
| `is-null` ⛔          | none       | _Any_        | _Boolean_ | Checks if the type of the input is _Null_ and returns `@true` if so and `@false` if not. |
| `is-int` ⛔           | none        | _Any_        | _Boolean_ | Checks if the type of the input is _Int_ and returns `@true` if so and `@false` if not. |
| `is-float` ⛔         | none        | _Any_        | _Boolean_ | Checks if the type of the input is _Float_ and returns `@true` if so and `@false` if not. |
| `is-numeric` ⛔       | none        | _Any_        | _Boolean_ | Checks if the type of the input is _Numeric_ and returns `@true` if so and `@false` if not. |
| `is-datetime` ⛔      | none        | _Any_        | _Boolean_ | Checks if the type of the input is _DateTime_ and returns `@true` if so and `@false` if not. |
| `is-boolean` ⛔       | none        | _Any_        | _Boolean_ | Checks if the type of the input is _Boolean_ and returns `@true` if so and `@false` if not. |
| `is-text` ⛔          | none        | _Any_        | _Boolean_ | Checks if the type of the input is _Text_ and returns `@true` if so and `@false` if not. |
| `is-file` ⛔          | none        | _Any_        | _Boolean_ | Checks if the type of the input is _File_ and returns `@true` if so and `@false` if not. |
| `is-directory` ⛔     | none        | _Any_        | _Boolean_ | Checks if the type of the input is _Directory_ and returns `@true` if so and `@false` if not. |
| `is-url` ⛔           | none        | _Any_        | _Boolean_ | Checks if the type of the input is _URL_ and returns `@true` if so and `@false` if not. |
| `is-array` ⛔         | none        | _Any_        | _Boolean_ | Checks if the type of the input is _Array_ and returns `@true` if so and `@false` if not. |
| `is-os` ⛔            | none        | _Any_        | _Boolean_ | Checks if the type of the input is _OS_ and returns `@true` if so and `@false` if not. |
| `is-empty` ⛔         | none        | _Any_ | _Boolean_ | Checks if the input is empty. Returns `@true` if a _Text_ input is an empty string, a _Boolean_ input is a `@false`, an _Array_ input has no elements or input is a _Null_. Otherwise `@false` is returned. |

## Unit Conversion Filters

| Filter              | Parameters | Input Type | Output Type | Notes |
|---------------------|------------|------------|-------------|-------|
| `c-to-f` ⛔           | none       | _Numeric_ | _Float_ | Converts the input number from degrees Centigrade to degrees Fahrenheit. |
| `f-to-c` ⛔           | none       | _Numeric_ | _Float_ | Converts the input number from degrees Fahrenheit to degrees Centigrade. |
| `c-to-k` ⛔           | none       | _Numeric_ | _Float_ | Converts the input number from degrees Centigrade to Kelvin.  The conversion fails if the input value is less than -273.15℃. |
| `k-to-c` ⛔           | none       | _Numeric_ | _Float_ | Converts the input number from Kelvin to degrees Centigrade. The conversion fails if the input value is less than 0K. |

## File System Filters

File system filters operate of _File_ and/or _Directory_ objects.

| Filter | Parameters | Input Type | Output Type | Notes |
|--------|------------|------------|-------------|-------|
| `fs-path` ⛔ | none | _File_ or _Directory_ | _Text_ | Full path to the file or directory. 🗒️ This is the default text for _File_ and _Directory_ objects. |
| `fs-name` ⛔ | none | _File_ or _Directory_ | _Text_ | Name of the file or directory, without path. |
| `fs-parent` ⛔ | none | _File_ or _Directory_ | _Directory_ | Parent directory of the file of directory. |
| `fs-extension` ⛔ | none | _File_ or _Directory_ | _Text_ | Extension of the file or directory or an empty string if no extension present. |
| `fs-base-name` ⛔ | none | _File_ or _Directory_ | _Text_ | Name of the file or directory, without path or extension. |
| `fs-drive` ⛔ | none | _File_ or _Directory_ | _Text_ | On Windows, the drive on which file or directory is located. On Linux an empty string is returned. |
| `fs-share` ⛔ | none | _File_ or _Directory_ | _Text_ | On Windows, the name of the network share on which the file or directory is located. On Linux an empty string is returned. |
| `fs-mod-date` ⛔ | none | _File_ or _Directory_ | _DateTime_ | Date & time the file or directory was last modified. |
| `fs-create-date` ⛔ | none | _File_ or _Directory_ | _DateTime_ | Date & time the file or directory was created. |
| `fs-access-date` ⛔ | none | _File_ or _Directory_ | _DateTime_ | Date & time the file or directory was last accessed. |

## Comparison & Logical Filters

| Filter | Parameters | Input Type | Output Type | Notes |
|--------|------------|------------|-------------|-------|
| `if` ⛔ | (a) _Any_, (b) _Any_ | _Any_  | see notes | If the input is truthy then (a) is copied to the output else (b) is copied to the output. The type of the output is the same as that of copied parameter. Parameter (b) may be omitted, in which case a _Null_ value is returned if the input is falsy. |
| `unless` ⛔ | (a) _Any_, (b) _Any_ | _Any_  | see notes | If the input is falsy then (a) is copied to the output else (b) is copied to the output. The type of output is the same as that of copied parameter. Parameter (b) may be omitted, in which case a _Null_ value is returned if the input is truthy. |
| `not` ⛔ | none | _Any_ | _Boolean_ | Inverts the logical value of the input. If the input is truthy then `@false` is returned or if the input is falsey then `@true` is returned. |
| `and` ⛔ | _Any_ | _Any_ | _Boolean_ | Logical _and_ operation. Returns `@true` if both of the input and parameter are truthy, otherwise `@false` is returned. |
| `or` ⛔ | _Any_ | _Any_ | _Boolean_ | Logical _or_ operation. Returns `@true` if either of the input and parameter are truthy, otherwise `@false` is returned. |
| `xor` ⛔ | _Any_ | _Any_ | _Boolean_ | Logical _xor_ operation. Returns `@true` if either of the input and parameter, but not both, are truthy, otherwise `@false` is returned. |
| `eq` ⛔ | _Text_ | _Text_ | _Boolean_ | Performs a case sensitive comparison of the input text with the text parameter and returns `@true` if they  are equal or `@false` if not. |
| `eq` ⛔ | same as input | _Any_ | _Boolean_ | Compares the input with the parameter for equality, as defined for the type. Returns `@true` if the the values are equal or `@false` if not. 🗒️ In the special case where the input is _Int_ then the parameter may be a _Float_, and vice versa, in which case the _Int_ value is converted to a _Float_ before comparing. |
| `neq` ⛔ | same as input | _Any_ | Boolean | Compares the input with the parameter for inequality, as defined for the type. Returns `@false` if the values are equal or `@true` if not. 🗒️ In the special case where the input is _Int_ then the parameter may be a _Float_, and vice versa, in which case the _Int_ value is converted to a _Float_ before comparing. |
| `lt` ⛔ | same as input | _Text_, _Numeric_ or _DateTime_ | _Boolean_ | Checks if the input is less than the parameter and returns `@true` if so or `@false` otherwise. 🗒️ In the special case where the input is _Int_ then the parameter may be a _Float_, and vice versa, in which case the _Int_ value is converted to a _Float_ before comparing. |
| `lte` ⛔ | same as input | _Text_, _Numeric_ or _DateTime_ | _Boolean_ | Checks if the input is less than or equal to the parameter and returns `@true` if so or `@false` otherwise. 🗒️ In the special case where the input is _Int_ then the parameter may be a _Float_, and vice versa, in which case the _Int_ value is converted to a _Float_ before comparing. |
| `gt` ⛔ | same as input | _Text_, _Numeric_ or _DateTime_ | _Boolean_ | Checks if the input is greater than the parameter and returns `@true` if so or `@false` otherwise. 🗒️ In the special case where the input is _Int_ then the parameter may be a _Float_, and vice versa, in which case the _Int_ value is converted to a _Float_ before comparing. |
| `gte` ⛔ | same as input | _Text_, _Numeric_ or _DateTime_ | _Boolean_ | Checks if the input is greater than or equal to the parameter and returns `@true` if so or `@false` otherwise. 🗒️ In the special case where the input is _Int_ then the parameter may be a _Float_, and vice versa, in which case the _Int_ value is converted to a _Float_ before comparing. |
| `eq-text` ⛔ | _Text_ | _Text_ | _Boolean_ | Performs a case insensitive comparison of the input and parameter _Text_ and returns `@true` if they are equal or `@false` if not. |
| `neq-text` ⛔ | _Text_ | _Text_ | _Boolean_ | Performs a case insensitive comparison of the input and parameter _Text_ and returns `@false` if they are equal or `@true` if not. |
