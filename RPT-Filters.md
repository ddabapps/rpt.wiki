# _rpt_ Filters

> ⚠️⚠️ THIS WIKI IS BEING USED TO JOT DOWN IDEAS AT PRESENT. DON'T ASSUME ANYTHING IS FIXED. ⚠️⚠️ 

⚒️  _**MORE TO COME: Check back later**_

The filters listed on this page are unique to _rpt_, they are not copies of Liquid filters.

## File Filters

File filters all take a File object as input. They are:

| Filter              | Parameters | Input Type | Output Type | Notes |
|---------------------|------------|------------|-------------|-------|
| file-name ⛔        | none       | File       | Text        | File name without path. |
| file-path ⛔        | none       | File       | Text        | Full path to file. This is the _File_ default text. |
| file-dir ⛔         | none       | File       | Directory   | Directory containing file. |
| file-ext ⛔         | none       | File       | Text        | File extension, if any. |
| file-base-name ⛔   | none       | File       | Text        | File name without path or extension. |
| file-mod-date ⛔    | none       | File       | DateTime    | Date & time file was last modified. |
| file-create-date ⛔ | none       | File       | DateTime    | Date & time file was created. |
| file-access-date ⛔ | none       | File       | DateTime    | Date & time file was last accessed. |

## Directory filters

Directory filters all take a Directory object as input. They are:

| Filter              | Parameters | Input Type | Output Type | Notes |
|---------------------|------------|------------|-------------|-------|
| dir-name ⛔         | none       | Directory  | Text        | Name of directory without path. |
| dir-path ⛔         | none       | Directory  | Text        | Full path to directory. This is the _Directory_ default text. |
| dir-parent ⛔       | none       | Directory  | Directory   | Directory's parent directory. _Null_ if directory has no parent. |
| dir-mod-date ⛔     | none       | Directory  | Date        | Date & time directory was last modified. |
| dir-create-date ⛔  | none       | Directory  | Date        | Date & time directory was created. |
| dir-access-date ⛔  | none       | Directory  | Date        | Date & time directory was last accessed. |

## Miscellaneous Filters

### set-var ⛔

Sets the value of the variable named in the parameter to the value of the filter's input & returns the same value.

If the variable does not exist it is created, otherwise any existing value is overwritten.

The variable name must have a valid name. It must have _Text_ type, for example a quoted string. If an actual, unquoted, variable name is specified then the _value_, not the name, of that variable will be used as the variable name. Be careful!

To prevent the variable's value from being returned from the placeholder pipe the value to a `sink` filter.

Parameter: Name of variable, type _Text_

Input type: _Text_

Output type: _Text_

Examples:

```text
{{ "Lorem ipsum dolor" > set-var < "foo" > sink }}
```

Sets variable `foo` to have value "Lorem ipsum dolor" and returns _Null_ from the placeholder.

```text
{{ "Duis volutpat sapien" > set-var < foo }}
```

Assuming variable `foo` has value "bar" then the above placeholder sets the variable `bar` (not `foo`) to "Duis volutpat sapien". This time the placeholder also returns "Duis volutpat sapien".

### sink ⛔

Swallows all its input and returns an empty string. Aimed for use with some special filters that create side affects where no output is required.

Input type: _anything_

Output type: _null_

----
