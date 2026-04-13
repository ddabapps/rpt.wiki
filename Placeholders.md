# Placeholders

> ⚠️⚠️ THIS WIKI IS BEING USED TO JOT DOWN IDEAS AT PRESENT. DON'T ASSUME ANYTHING IS FIXED. ⚠️⚠️ 

## Introduction

Placeholders are written using a mini language called _Treacle_.[1] They are delimited by pairs of opening and closing curly braces, i.e. `{{` and `}}`. The content between the curly braces determines what text replaces the placeholder. Placeholders may span more than one line. 

Placeholders may call other placeholders recursively. Each time a placeholder is evaluated it is replaced by the resulting value.

The content of a placeholder is made up of several components:

* Source - This is the only required component.
* Filters
* Iterators
* Assignment

All placeholders return a value.

There is also a special comment placeholder, delimited by triplets of opening and closing curly braces: i.e. `{{{` ... `}}}`.

Placeholders are evaluated starting at the first line of text with multiple placeholders in each line being evaluated left to right.

All the above are described in the following sections. There is also an appendix that formally defines the placeholder syntax in a BNF-like notation.

## Source

Every placeholder has exactly one source. The simplest placeholder has only got a source and the value of the source is returned from the placeholder. Here's an example of a trivial placeholder:

    {{ @now }}

This placeholder simply returns the date and time that the current execution of _rpt_ was started.

1. A user-defined variable
2. A predefined command
3. A literal value
4. A nested placeholder
5. Special variable

Each of the above entities are described in a sub-section below. However please note that some of them can also be used elsewhere in a placeholder.

### User-defined variables

A user-defined variable has a name, a type and stores data. It is represented by an identifier that starts with a letter and is followed by zero or more letter, digit, `_` or `-` characters. The variable's value is set at run time in one of four ways:

1. From an environment variable. 

    An environment variable of the form `RPTVAR_foo` creates a variable named `foo` whose value is the environment variable's value. The type of the variable is determined as follows:

    * _Null_ if the environment variable is not set.
    * _Int_ if the environment variable can be interpreted as an integer. 
    * _Float_ if the environment variable can be interpreted as a floating point value.
    * _Text_ otherwise.

2. From a variable definition file.

    A variable definition file has entries of the form `foo=bar`. Such an entry creates a variable `foo` with value `bar`. The type of the variable is determined as follows:

    * _Null_ if the definition has form `foo=`
    * _Text_ if the value part is quoted text, e.g. `foo="bar"` and `bob='alice'`
    * _Int_ if the value part can be interpreted as an integer, e.g. `foo=42`
    * _Float_ if the value part can be interpreted as a floating point value, e.g. `alice=56.789` and `bob=42.0`
    * _Array_ is the value part is a comma separated list of values, enclosed in square brackets, e.g. `alice=[12,"foo",42.6,["nested", "array"]]` or `bob=[]` (empty array).
    * _Text_ otherwise.

3. From the command line.

    Each value is defined by creating a parameter of the form `foo=bar` where the name and value is determined using the same rules and for variable definition files.
    
4. From an assignment statement with a placeholder

    This is done using the `:=` operator, e.g. `{{ alice := 42; }}`. See below for details.

Variables are defined in the order given, with any later definition overriding an earlier definition for variables of the same name.

The value of the variable is used as the placeholder source.

If a variable is used that has not been defined it has a _Null_ value.

### Predefined commands

A command is an identifier preceded by an `@` character. The identifier has the same format as a variable name (see above). A command's value is obtained by calling a predefined internal function of _rpt_.

Some commands are used on their own, while others take _parameters_ (see below).

The return value of the command is used as the placeholder source.

### Literal values

The source can be specified as a literal value. 

🗒️ This type of source is pretty useless on its own since the placeholder just returns the literal value, and so has no advantage over just including the literal value directly and not bothering with the placeholder. Literal values are only of any use when combined with filters (see below).

There are two types of literal value: text and numeric.

🗒️ Behind the scenes, literal value sources are converted into objects of the related data type. For a data type T, and a literal value L, the literal value is an alias for `{{ @construct < T,L }}`

#### Text literals

Literal text is plain text enclosed in double or single quotes. If the literal text contains the quote character it must be preceded by a backslash `\` character (`\'` or `\"`). Similarly to enter a backslash it must be doubled (`\\`).

String literals can not be split across lines. It is a syntax error not to close a string literal before the end of a line. To enclose a line feed or carriage return within a string literal use the C style `\n` for a line feed (ASCII 10) and `\r` for a carriage return (ASCII 13). Tabs can also be entered using `\t`.

The value of a text literal is used as the placeholder source after replacing any escape characters with their associated characters.

#### Numeric literals

Numeric literals are decimal numbers that may be integers, such as `42`, or real (floating point) numbers such as `-42.56`. To force a whole number to be treated as a real number, include a decimal point followed by a zero, so `42` is an integer while `42.0` is a real number.

Real numbers may also be entered in scientific format, for example `0.56e-42` and `10E6`. Either `E` or `e` can be used to prefix the exponent.

The value of a numeric literal is used unchanged as the placeholder source.

### Nested placeholders

The source of one placeholder can come from the output of another placeholder. The use cases for this are arcane, and unless filters are used, pointless.

### Special variables

These variables have names that begin with `%`. Some special variables are only available in some contexts while other may have a different meaning in different contexts. If a special variable is used outside its context it always has the value `@null`.

The following table lists all the available variables.

| Variable | Context | Description |
|----------|---------|-------------|
| `%%`     | Nested placeholder | This stores the value at the place in the filter chain at which the nested placeholder is called. |
| `%%`     | Iteration | The value of the current element in the iteration. |
| `%@`     | Iteration | The currently accumulated value in iterators that reduce the dimension of arrays. |
| `%_`     | Iteration | The whole of the array or text string being iterated. |
| `%#`     | Iteration | The index of the current element in the array or text string being iterated, as an _Int_. |
| `%:xxx`  | Global | The value of an environment variable whose name is `xxx`. For example `%:USERPROFILE`. If the named environment variable doesn't exist then `@null` is returned. |
| `%^`     | Global | An array of _Text_ containing the command line parameters. `%^[0]` contains the name of the program, while `%^[1]` contains the first parameter. If there is no parameter at the given index then the value is `@null` |

---------

#### Use in iterators

🚧 TODO - add this content. 🚧

#### Use of `%%` in nested placeholders

In the case of nested placeholders the value of `%%` is the value at the place in the filter chain in which the nested placeholder is located. For example, if we have the following nested placeholder:

```
{{ 42 > {{ %% > plus < 7}} }}
```

the value `42` is passed down the pipe into the nested placeholder, so it returns `49`.

If however we manipulate the source value before calling the nested placeholder then the value passed to it will be different. For example, with the following placeholder:

```
{{ 42 > gt < 56 > {{ %% > if < "true", "false" }} > upcase }}
```

_Int_ value `42` is piped into the `gt` filter which outputs a _Boolean_. This is the value that is piped into the nested placeholder and so `%%` has a _Boolean_ value, which on this occasion is `@false`. This value is then piped to the `if` filter which returns either `true` or `false` (in this case `false`). The output of the nested placeholder then continues down the filter chain and is upper cased, resulting in the outer placeholder returning `FALSE`.

🗒️ The above placeholder is for illustrative purposes only; it could be rewritten without a nested placeholder.

### Examples of source-only placeholders

Here are five examples of simple placeholders:

1. User-defined variable: `{{ my-variable }}` - replaced by the value of `my-variable`
2. Predefined command: `{{ @cmd }}` - replaced by the output the `@cmd` command
3. Literal _Int_ value: `{{ 42 }}` - replaced by the integer `42`
4. Literal _Text_ value: `{{ "pointless" }}` - replaced by the text `pointless`
5. Nested simple placeholder: `{{ {{ 56.7 }} }}` - replaced by the floating point output of the placeholder, i.e. `56.7`
6. Special variable: `{{ %% }}` - replaced by _Null_ since `%%` is used outside the contexts for which it is designed.
7. Special variable: `{{ %:USERPROFILE }} - replaced by the path of the current user's profile directory on Windows, as _Text_.

🗒️ All except examples 1, 2 & 7 above are pretty useless and wouldn't normally be used.

## Filters

A source value can be manipulated by passing the value through one or more filters. Filters are predefined functions that can be chained together. They are delimited by `>` characters. Data is piped from left to right through the filters. Some filters take one or more parameters (see below).

Here are some example placeholders that use simple filters:

1. `{{ my-variable > foo }}` - The value of `my-variable` is passed through filter `foo` to get the text that replaces the placeholder.
2. `{{ @cmd > foo > bar }}` - The value of command `@cmd` is first passed through filter `foo` then its output is passed through filter `bar` that outputs the value used to replace the placeholder.
3. `{{ "plain text" > foo }}` - The text `plain text` is piped into filter `foo` which processes the text and returns the result.

🗒️ You may use `|` in place of `>` to make the placeholder look more like _Liquid_.

## Parameters

Parameters send their data to the preceding command or filter like a reversed pipe. The "parameter pipe" is denoted by a `<` character. Data flows from right to left through the parameter pipe. There may be more than one parameter, in which case they are separated by commas.

Here are some placeholders that use parameters:

1. `{{ @cmd > foo < 'some text', 42 > bar }}` - The output of `@cmd` is piped to the `foo` filter, which accepts two parameters, the text `some text` and the integer `42`. The output of `foo` is then piped to `bar` which finally returns the replacement text.
2. `{{ @cmd > foo < {{ param-variable }}, {{ @param-cmd }} }}` - Here we have an example that further illustrates _rpt_'s recursive nature. Filter `foo` takes two parameters, both of which have their values given by placeholders, `param-variable` and `@param-cmd` respectively.
3. `{{ @cmd < 'some text', 42 > foo }}` - Here `@cmd` itself takes two parameters then pipes the resulting output to filter `foo`.

🗒️ You may use `:` in place of `<` to make the placeholder look more like _Liquid_.

## Assignment

Variables can be given values within placeholders using the `:=` assignment operator. If the variable already exists then its value is overwritten. If the variable does not exist then it is created with the given value. The variable is set to the return value of the last filter, or the source if there are no filters.

Note that, by default, the placeholder returns its value as normal. However, this behaviour is often inconvenient when simply assigning a variable whose value is to be used later. See below for details of how to use the `;` operator to suppress placeholder output.

Here are some example assignment placeholders:

1. `{{ foo := 42 }}` - variable `foo` is given the integer value `42`. The placeholder returns `42`.
2. `{{ foo := 56 ; }}` - variable `foo` is given the integer value `56`. The placeholder returns _Null_.
3. `{{ bar := "alice" > upcase }}` -  variable `bar` is assigned value `ALICE`. First "alice" is piped through the `upcase` filter (which outputs `ALICE`) and then `ALICE` is assigned to `bar` and then returned from the placeholder.
4. `{{ bar := "bob" > upcase ; }}` - similar to the above example variable `bar` is assigned value `BOB`, which is the output of the filter. The placeholder returns _Null_.

## Return value & type

By default each placeholder returns a value. The value is the output of the last filter in the placeholder, or if there are no filters, the output of the source. However the placeholder can be forced to return a null value by inserting a `;` character before the placeholder's closing `}}`.

The data type of the returned value is that of the last filter's output, the source output if there are no filters or null if the output suppression operator (`;`) has been used.

When a placeholder is resolved recursively then the returned data type is used. When a placeholder is called directly from within a document then the data is converted to text using the default text conversion method for the data type. Note that a _Null_ output is rendered as an empty string. For details of other default text conversions see [Data Types](https://github.com/delphidabbler/rpt/wiki/Data-types).

## White space control

_Treacle_ provides four white space control operators that specify the effect on surrounding white space: `-`, `=`, `:` and `#`.

The operators are explained below.

🗒️ Since these operators affect the text surrounding a placeholder they only have an effect when a placeholder is embedded in the text. Consequently the operators are meaningless if used in nested placeholders. It follows that the operators should not be used in nested placeholders; if they are present they will be ignored.

### `-` and `=` operators

Normally a placeholder is simply replaced by its return value within the text without any effect on surrounding white space.

This can cause problems when a placeholder resolves to an empty string. For example:

```
Lorem {{ "ipsum" }} sit {{ "" }} amet.
```

Resolves to:

```
Lorem ipsum sit  amet.
```

The white space around `ipsum` is required, but the double space between `sit` and `amet` may not be what is required.

To get round this problem the `=` and `-` white space control operators are provided. These must be placed either immediately after a placeholder's opening `{{` symbols or immediately before the closing `}}` symbols, for example `{{-` and `=}}`. (There is an exception to this placement rule if the `=` operator is also used - see below.)

The operators only have an effect if the placeholder's return value is null or an empty string. They then have the following effect:

- `{{=` - Suppresses all white space between any preceding text and the placeholder. If there is no preceding text on the same line then any white space from the start of the line is suppressed.
- `=}}` - Supresses all between the placeholder and any following text. If there is no following text then white space up to, but not including, the end of the line is suppressed.
- `{{-` - Suppresses any single white space character immediately before, and on the same line as, the placeholder.
- `-}}` - Suppresses any single white space character immediately after, and on the same line as, the placeholder.

Note that neither of these operators will remove any line end character sequences from the text.

### `:` and `#` operators

Sometimes we may want to delete a line containing only a placeholder if the placeholder resolves to an empty string. This is where the `:` and `#` operators come into play.

These operator must be placed immediately before the placeholder's closing `}}` symbol, e.g. `:}}` or `#}}`. If either the `-` or `=` operators are also required then `:` or `#` must come between either `-` or `=` and `}}`. For example `=:}}` and `-#}}`.

🗒️ The `:` and `#` operators are mutually exclusive - only one of them may be used in any placeholder.

Both operators cause the line containing the placeholder to be deleted only if, after resolving the placeholder the line containing the placeholder is empty. The operators differ in the condition that causes the deletion to take place, as follows:

- `:` - Triggers line deletion if the placeholder resolves to an empty string, regardless of how the empty string was generated.
- `#` - Triggers line deletion only if the placeholder returns a null value.

Consider the following placeholders:

```
Lorem
{{ @if < foo, "Bar", "" :}}
{{ @if < foo, "Bar", "" #}}
Ipsum
```

If `foo` is truthy then both placeholders resolves to "Bar" and both lines containing the placeholders are written as expected:

```
Lorem
Bar
Bar
Ipsum
```

If `foo` is false then both placeholders return value has type _Text_ and they both resolve to an empty string. The first placeholder's `:` operator causes the line containing it to be removed, but the second placeholder is simply replaced by an empty string and leaves the line in place, because the return value does not have type _Null_:

```
Lorem

Ipsum
```

If we now change the code as follows:

```
Lorem
{{ @if < foo, "Bar", @null :}}
{{ @if < foo, "Bar", @null #}}
Ipsum
```

then both placeholders return _Null_ when `foo` is false and cause the line containing them to be removed. The placeholder with the `:` operator does this because a _Null_ return value resolves to an empty string. The placeholder with `#` operator now removes the line because the return value is _Null_:

```
Lorem
Ipsum
```

The above examples only work if the placeholder is on a line on its own with no other text or white space. When there is text we won't want the line to be deleted, but we may want to delete the line if it only contains white space. Consider the following example:

```
Lorem
   {{ foo  :}}
Ipsum
```

If the placeholder resolves to any empty string then the code resolves to:

```
Lorem
   
Ipsum
```

Where the apparently empty line actually contains three spaces. The `:` operator didn't get rid of the line. The `=` operator comes to the rescue here. Changing the code to:

```
Lorem
   {{= foo =:}}
Ipsum
```

gives the wanted result when the placeholder resolves to an empty string, i.e.:

```
Lorem
Ipsum
```

Here the first `=` operator got rid of the leading spaces. The second `=` operator wasn't strictly needed here, but it is safer to include it in case any trailing spaces were present. Once `=` has done its work the line was empty and so `:` deleted the line.

Note that, if there are multiple placeholder on a line without other text the line can be deleted in the case that all the placeholders resolve to empty strings like this:

```
   {{ p1 }} {{ p2 }}  {{= p3 =:}
```

The `=` and `:` operators are only needed with `p3` because placeholders are evaluated left to right. In the case when all placeholders resolve to empty strings `{{ p1 }}` is first deleted, then `{{ p2 }}` is deleted leaving only white space before `{{= p3 =:}}`. The leading `=` operator gets rid of that white space and the trailing `=` removes any trailing white space. The line is now empty and `:` removes it.

## Comments

There is one special placeholder for adding comments to a text file that will be stripped from the rendered version. Comments take the form:

```text
{{{ comment text here }}}
```

Comments can span lines like this:

```text
{{{ multi
Line comment
}}}
```

Everything between the opening `{` and closing `}`, inclusive, is removed from output (strictly speaking the placeholder returns _Null_, which resolves to an empty string).

White space surrounding the comment is treated in exactly the same way as with a normal placeholder. The same white space control operators are available (see above). In the case of comments, the operators either follow the comment's opening `{{{` symbols or precede the closing `}}}` symbols, for example `{{{-`, `=}}}`, `:}}}` and `=#}}}`.

## Examples

Here are a few examples how source text is transformed after running _rpt_.

### Example #1

```text
Lorem ipsum {{ foo }} sit amet.
```

This is the simplest possible example, containing just one placeholder. If `foo` = "delorum" then the resulting text is:

```text
Lorem ipsum delorum sit amet.
```

### Example #2

```text
The file name is {{ file }} with extension .{{ ext }}.
```

We're going to use recursive placeholders here.t If we have variables:

* `file` = "foo.{{ ext }}"
* `ext` = "bar"

Then `file` will evaluate to "foo.bar" the result will be:

```text
The file name is foo.bar with extension .bar.
```

### Example #3

```text
Lorem ipsum dolor {{ foo > to-upper }}.
{{ bar > append: " " > append: {{ extra }} }}.
  -- copyright (c) {{ @now > month-name > to-lower }} {{ @now > year }}.
```

This shows filters in use, one of which has recursive parameters. Assume that the following variables are defined:

* `foo` = "sit amet"
* `bar` = "Donec tristique pharetra"
* `extra` = "odio"

Also assume that `@now` returns the date and time that _rpt_ was executed - say it's some time on 1st January 2023. Finally assume that the following filters are provided:

* `to-upper` - converts the input string data to upper case.
* `to-lower` - converts the input string data to lower case.
* `append` - appends the string given by the parameter to the input string data.
* `month-name` - extracts the full month name from the input date.
* `year` - extracts the 4 digit year from the input date.

In the first line the value of `foo` is converted to upper case. In the second line a space is appended to the value of `bar` and then the value of `extra` is appended to the result - admittedly there's a simpler way to do this! In the third line the month name in lower case and the year are inserted. Here's the result:

```text
Lorem ipsum dolor SIT AMET.
Donec tristique pharetra odio.
  -- copyright (c) january 2023.
```

### Example #4

Here's a simple example that illustrates the use of plain text as placeholder source. For a change we use the `|` character instead of `>` as the filter delimiter:

```text
lower {{ "upper" | to-upper }} lower
```

The text in the placeholder is simply converted to upper case resulting in this output:

```text
lower UPPER lower
```

### Example #5

Given that the character sequences `{{` and `{{{` are interpreted by _rpt_ as placeholders, how do you include those sequences in your output unchanged? The following input does the job:

```text
This is a simple placeholder: {{ "{{" }} @command > filter }}.
```

This is rendered as:

```text
This is a simple placeholder: {{ @command > filter }}.
```

This works because `{{ "{{" }}` takes the text literal `"{{"` as its source and returns it from the placeholder as `{{`, which replaces the placeholder. The rest of the line after the placeholder is output literally. Note that the `}}` sequence is output literally because it is not matched with an opening `{{`.

The comment placeholder opener, `{{{`, is dealt with similarly using the placeholder `{{ "{{{" }}`.

### Example #6

Say you want to include a blank line in your text if and only if the variable `want-blank` is truthy. Here's a way to do it using the `#` white space control operator:

```text
Lorem
{{ @if < want-blank, "", @null #}}
Ipsum
```

If `want-blank` is truthy then the placeholder returns an empty string, which means the placeholder is replaced by nothing and the following new line is written, resulting in a blank line. But, when `want-blank` is falsey, the placeholder returns `null`, causing the placeholder and the line containing it to be deleted.

🗒️ Note that we used the `#` operator here, rather than `:`. This is because `#` triggers line deletion only if the placeholder returns a _Null_ type value. Using `:` would have deleted the line in both cases, because it deletes lines when the placeholder resolves to an empty string, which both "" and `@null` do.

In fact, because `@if` returns null by default if its third parameter is omitted, the code above can be shortened as follows (although the intent of the code is now less clear):

```text
Lorem
{{ @if < want-blank, "" }}
Ipsum
```

### Example #7

This example shows how to compare values and and make decisions based on the result of the comparisons.

🗒️ Here we're using the Liquid format to avoid the literal `>` and `<` operators which could be confused with comparison operators in this context.

```
{{ value := 0 | prepend: "Value = " }}
{{ value | eq: 0 }}
{{ value | eq: 0 | if: "zero", "non-zero" }} 
{{ value := 42 | prepend: "Value = " }}
{{ value | eq: 0 }}
{{ value | eq: 0 | if: "zero", "non-zero" }} 
```

The expected output is:

```
Value = 0
1
zero
Value = 42
0
non-zero
```

Here's what is happening:

1. The first command sets `value` to `0`. This value is then piped into the `prepend` filter which adds the text `Value = ` to the value. The placeholder then returns this as the text `Value = 0`.
2. The second command checks if `value` is equal to zero by using the `eq` filter. This returns `@true`. This value is then returned from the placeholder, which renders `@true` as `1`.
3. The third command performs the same check with `eq` as the second command which again has result `@true`. This time `@true` is not returned from the placeholder but is instead piped into the `if` filter. `if` then returns its first (true) parameter as the string `zero`. This becomes the placeholder's return value which is rendered as-is.
4. The fourth command changes `value` to `42`, then performs similarly to the first command, this time outputting `Value = 42`.
5. The fifth command is similar to the second command except this time `eq` returns `@false` which is rendered as `0`.
6. The sixth command is similar to the third command except that now `@false` is piped from `eq` into `if` which returns its second (false) parameter, `non-zero`.

### Example #8

This example shows how to use multiple comparisons. It does this by using a nested placeholder. Line suppression and output suppression are also demonstrated.

🗒️ Once again we're using Liquid format to avoid the literal `>` and `<` operators which could be confused with comparison operators in this context.

```
{{ value := 0; #}}
{{ value | eq: 0 | if: "zero", {{ value | gt: 0 | if: "positive", "negative"  }} }} 
{{ value := 42; #}}
{{ value | eq: 0 | if: "zero", {{ value | gt: 0 | if: "positive", "negative"  }} }} 
{{ value := -56; #}}
{{ value | eq: 0 | if: "zero", {{ value | gt: 0 | if: "positive", "negative"  }} }} 
```

The expected output is:
```
zero
positive
negative
```

First of all, the placeholders at lines 1, 3 and 5 that assign to `value` return _Null_ (because of the `;` operator) which the `#` operator acts upon to remove the line containing the placeholder.

Lines 2, 4 and 6 are all identical. First the value of `value` is piped into the `eq` filter which checks if value is zero. The result of the comparison (_Boolean_) is piped into the `if` filter. If the input to `if` is `@true` then the value is `0` and `zero` is output from the filter and then from the placeholder. If the input to `if` is `@false` then the nested placeholder that forms second parameter of `if` is called. This nested placeholder now pipes `value` into the `gt` operator to check if the value is greater than zero. The _Boolean_ result is piped to an `if` filter which returns `positive` if `gt` returned `@true` or `negative` otherwise. The nested placeholder returns the chosen string value which is then returned from the outer level `if` filter and hence from the outer placeholder. Note that the nested placeholder is only called when `value` is not `0`.

## Footnotes

[1] _Treacle_ placeholders are influenced by [_Liquid_ filters](https://shopify.dev/api/liquid/filters). _Treacle_ can be thought of as a less intelligent (or stupid) version of _Liquid_ because it lacks _Liquid's_ flow of control operations. In British slang the word [_thick_](https://dictionary.cambridge.org/dictionary/english/thick) is used to mean stupid. And treacle is a very thick liquid 😄. 

