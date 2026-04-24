# Liquid Filters 💧

> **⚠️⚠️ Filters on this page are subject to change or removal. ⚠️⚠️**

⚒️  _**MORE TO COME: Check back later**_

The filters listed on this page are based on, and have similar syntax and purpose to, [Liquid](https://shopify.github.io/liquid/) filters. They are not guaranteed to work in exactly the same way as the Liquid versions, but they emulate the behaviour as closely as is practical.

> 🗒️ Filters with a ⛔ suffix are not yet implemented, those suffixed 🚧 are under development and those suffixed ❓ are being considered for removal. Commands with no suffix have been implemented _and_ tested.
>
> ⚠️ Filters on this page are subject to change or removal.
>
> ⚠️ Not all liquid filters will necessarily be implemented.

The examples included with many of the filters are copied or adapted from the Liquid documentation and so use the Liquid `|` pipe and `:` parameter symbols instead of the `>` and `<` symbols normally used by _rpt_.

A link to the original Liquid documentation is included with each filter.

## [`abs`](https://shopify.github.io/liquid/filters/abs/)

Returns the absolute value of a numberish value provided on its input. If the input is not numberish then an error is reported.

Parameters: _none_

Input type: _numberish_

Output type: _Number_ (_Int_ if input was, or was converted to, _Int_ or _Float_ if input was, or was converted to,  _Float_)

Example:

```text
{{ -17 | abs }}
{{ -56.42 | abs }}
{{ 4 | abs }}
{{ "42" | abs }}
```

Outputs

```text
17
56.42
4
42
```

## [`append`](https://shopify.github.io/liquid/filters/append/)

Appends the text given as a parameter to the input and returns the result.

Parameter: text to be appended, type _textish_.

Input type: _textish_

Output type: _text_

Example:

```text
{{ "/my/fancy/url" | append: ".html" }}
```

Outputs

```text
/my/fancy/url.html
```

## [`at_least`](https://shopify.github.io/liquid/filters/at_least/)

Limits a number to a minimum value. This filter outputs the larger of the input number and the parameter.

Parameter: minimum number to be output, _Numeric_

Input type: _Numeric_

Output type: _Numeric_ (_Int_ if both the input and parameter have type _Int_, otherwise _Float_.)

Example:

```text
{{ 4 | at_least: 5 }}
{{ 4 | at_least: 3 }}
{{ 5.2 | at_least: 5.1 }}
{{ 5.2 | at_least: 5.9 }}
{{ 5.2 | at_least: 6 }}
{{ 7 | at_least: 6.5 }}
```

Outputs

```text
5
4
5.2
5.9
6.0
7.0
```

## [`at_most`](https://shopify.github.io/liquid/filters/at_most/)

Limits a number to a maximum value. This filter outputs the smaller of the input number and the parameter.

Parameter: maximum number to be output, _Numeric_

Input type: _Numeric_

Output type: _Numeric_ (_Int_ if both the input and parameter have type _Int_, otherwise _Float_.)

Example:

```text
{{ 4 | at_most: 5 }}
{{ 4 | at_most: 3 }}
{{ 5.2 | at_most: 4.8 }}
{{ 5.2 | at_most: 5.9 }}
{{ 5 | at_most: 6.8 }}
{{ 7.9 | at_most: 6 }}
```

Outputs

```text
4
3
4.8
5.2
5.0
6.0
```

## [`capitalize`](https://shopify.github.io/liquid/filters/capitalize/) ⛔

Makes the first character of a string capitalized and converts the remaining characters to lowercase.

Parameters: none

Input type: Textish

Output type: Text

Example:

```text
{{ "title" | capitalize }}
{{ "my GREAT title" | capitalize }}
```

Outputs

```text
Title
My great title
```

## [`ceil`](https://shopify.github.io/liquid/filters/ceil/) ⛔

Rounds an input _Float_ up to the nearest whole number.

Parameter: none.

Input type: _Floatish_

Output type: _Int_

Example:

```text
{{ 1.2 | ceil }}
{{ 2.0 | ceil }}
{{ 183.357 | ceil }}
```

Outputs:

```text
2
2
184
```

## [`compact`](https://shopify.github.io/liquid/filters/compact/) ⛔

Removes any _Null_ values from an array.

Parameters: None

Input type: _Array_

Output type: _Array_

🗒️ I'm unsure whether Liquid supports nested arrays, and if so, whether the arrays should be recursed when removing _Null_ elements. Since _rpt_ does support nested arrays, it seems logical that they should also have _Null_ elements removed.

💡 The Liquid docs state that "nil" values are removed from arrays, which I take to mean that empty strings, and other empty values (e.g. empty arrays) are left in place. Therefore a custom _rpt_ filter (`compact-empty`?) could be defined to remove any values that their type defines as empty.

Example:

```text
{{ ["business","celebrities",{{@null}},"lifestyle","sports",{{@null}},"technology"] | compact }}
{{ [2.3, 4, {{@null}}, "foo", [{{@null}}, "bar"], 56] }}
```

Outputs

```text
["business","celebrities","lifestyle","sports","technology"]
[2.3,4,"foo",["bar"],56]
```

## [`concat`](https://shopify.github.io/liquid/filters/concat/) ⛔

Concatenates two arrays. A new array is output comprising the input array's elements followed by the elements of the array provided as a parameter.

Parameter: The array to be concatenated to the input array. Type _Array_.

Input type: _Array_

Output type: _Array_

🗒️ The Liquid specification provides for only a single parameter array, meaning that multiple arrays can only be concatenated by chaining more than one `concat` filters.

💡 Create a custom _rpt_ filter (`concat-arrays`?) that can take any number of array parameters and so perform multiple concatenations at the same time.

Example:

```text
{{ fruits := "apples, oranges, peaches" | split: ", " ; }}
{{ vegetables := "carrots, turnips, potatoes" | split: ", " ; }}
{{ food := fruits | concat: vegetables }}
```

Outputs:

```text
["apples","oranges","peaches","carrots","turnips","potatoes"]
```

Example of chained concatenation (assuming we still have the `fruits` and `vegetables` variables defined above):

```text
{{ furniture := "chairs, tables, shelves" | split: ", " ; }}
{{ everything := fruits | concat: vegetables | concat: furniture }}
```

Outputs:

```text
["apples","oranges","peaches","carrots","turnips","potatoes","chairs","tables","shelves"]
```

## [`date`](https://shopify.github.io/liquid/filters/date/) ⛔

Formats a _DateTime_ as a _Text_ value according to the format string passed as a parameter. The format string has the same syntax as [strftime](https://man7.org/linux/man-pages/man3/strftime.3.html).

Parameter: date formatting string, type _Text_.

Input type: _DateTime_

Output type: _Text_

Example (assuming `@now` is returning `2015-07-17`):

```text
{{ @now | date: "%a, %b %d, %y" }}
{{ @now | date: "%Y" }}
```

Outputs:

```text
Fri, Jul 17, 15
2015
```

## [`default`](https://shopify.github.io/liquid/filters/default/)

Provides a default value for any input with no assigned value. The filter's parameter is output if the input is _Null_, false, or is the empty string.

To allow the input to be false, and have that value not replaced with the default value, set the optional second parameter to true.

Parameters: 

1. The default value to use, type _Any_.
2. Flag indicating whether to pass Boolean false values on input to output without replacement with the default value. Type _Boolean_. Optional: default is `@false`.

Input type: _Any_

Output type: _Any_

⚠️ In Liquid (from v5.0.0) the optional 2nd parameter has to be named `allow_false`. Since _Treacle_ does not support named parameters, the Boolean parameter must be specified without naming it.

Examples

In this first example `product_price` starts off undefined, so the default value is used. `product_price` is then given a value so that value is used. Finally `product_price` is set to the empty string the default value is again used.

```text
{{ product_price | default: 2.99 }}
{{ product_price := 4.99; }}
{{ product_price | default: 2.99 }}
{{ product_price := ""; }}
{{ product_price | default: 2.99 }}
```

Outputs

```text
2.99
4.99
2.99
```

The following shows how to allow false to be passed through from input to output. In the 1st placeholder the input of `@false` causes the default value to be used. The 2nd placeholder passes `@false` through to output. The third placeholder once again outputs the default because the empty string is input: the 2nd parameter has no effect in this case.

```text
{{ @false | default: true }}
{{ @false | default: true, true }}
{{ "" | default: true, true }}
```

Outputs

```text
true
false
true
```

🗒️ _Treacle_ follows _Liquid_ in that it renders Boolean `@true` and `@false` as `true` and `false` respectively.

## [`divided_by`](https://shopify.github.io/liquid/filters/divided_by/) ⛔

Divides the number on the input by the number passed as a parameter.

The result is of the same type as the divisor (i.e. the parameter). So if the divisor is an integer then the result will be rounded down to the nearest integer. In the case where the divisor is floating point then the result will also be floating point, with no rounding.

Parameter: the divisor (must not be 0), type _Int_ or _Float_

Input type: _Int_ or _Float_

Output type: _Int_ or _Float_ (same as parameter)

Example:

```text
{{ 20 | divided_by: 7 }}
{{ 20 | divided_by: 7.0 }}
{{ 25.5 | divided_by: 8 }}
{{ 25.5 | divided_by: 8.7 }}
```

Outputs

```text
2
2.8571428571
3
2.9310344828
```

Notes:

1. To force floating point division when the parameter is an integer use an embedded placeholder with the _rpt_ `int-to-float` filter, as follows:

        {{ 20 | divided_by: {{ 7 | int-to-float }} }}

2. Dividing a floating point value by an integer is equivalent to doing a floating point division and taking the floor of the result. So the following two placeholders will return the same result:

        {{ 42.5 | divided_by: 7 }}
        {{ 42.5 | divided_by: 7.0 | floor }}

3. 👀 See also the less complicated _rpt_ `div` (integer division) and `divide` (floating point division) filters.

## [downcase](https://shopify.github.io/liquid/filters/downcase/) ⛔

Converts each character of text from the input into lower case.

Any type other than text is first converted to text and then processed.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "Parker Moore" | downcase }}
{{ "apple" | downcase }}
```

Outputs

```text
parker moore
apple
```

## [`escape`](https://shopify.github.io/liquid/filters/escape/) ⛔

Escapes input text by replacing characters with HTML entities (so that the text is valid for use in HTML). It doesn’t change input that doesn't have anything to escape.

⚠️ Passing already escaped text through `escape` will escape the introductory `&` characters of HTML entities. To avoid this use `escape_once` instead.

🗒️ _rpt_ implementation notes:

1. Only those characters that have special meaning in HTML and XHTML are converted. Other characters that may have equivalent HTML entities are passed through unchanged.
2. Like _Liquid_, `&#39` is used for single quotes to avoid a potential problem using the symbolic entity `&apos;` with Internet Explorer 🙁.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "Have you read 'James & the Giant Peach'?" | escape }}
{{ "Tetsuro Takara" | escape }}
{{ "A &amp; B" | escape }}
```

Outputs

```text
Have you read &#39;James &amp; the Giant Peach&#39;?
Tetsuro Takara
A &amp;amp; B
```

💡 INFO TO HELP IMPLEMENT: see `escape_once` below.

## [`escape_once`](https://shopify.github.io/liquid/filters/escape_once/) ⛔

Escapes input text by replacing characters with HTML entities (so that the text is valid for use in HTML) without changing existing escaped entities. It doesn’t change input that doesn't have anything to escape.

🗒️ _rpt_ implementation notes:

1. Only those characters that have special meaning in HTML and XHTML are converted. Other characters that may have equivalent HTML entities are passed through unchanged.
2. Like _Liquid_, `&#39` is used for single quotes to avoid a potential problem using the symbolic entity `&apos;` with Internet Explorer 🙁.
3. Only those symbolic entities defined by W3C are preserved.
4. Symbolic entities that omit the terminal `;` character are not preserved.
5. All decimal and hexadecimal numeric entities are preserved.

Parameters: none

Input type: _Textish_

Output type: _Text_

Examples:

```text
{{ "1 < 2 & 3" | escape_once }}
{{ "1 &lt; 2 &amp; 3" | escape_once }}
```

Outputs

```text
1 &lt; 2 &amp; 3
1 &lt; 2 &amp; 3
```

💡 INFO TO HELP IMPLEMENT:

* [Reserved characters](https://developer.mozilla.org/en-US/docs/Glossary/Entity)
* [List of all symbolic entities](https://html.spec.whatwg.org/entities.json)
* Lack of terminal `;`is a parse error.
* Numeric entity format is `&#nnnn;` or `&#xhhhh;` where `nnnn` is the code point in decimal form, and `hhhh` is the code point in hexadecimal form.

## [`first`](https://shopify.github.io/liquid/filters/first/) ⛔

Returns the first item of an array, or _Null_ if the array was empty.

Parameter: none.

Input type: _Array_

Output type: _Any_ (type of first element)

Example:

```text
{{ "Ground control to Major Tom." | split: " " | first }}
```

Outputs

```text
Ground
```

## [`floor`](https://shopify.github.io/liquid/filters/floor/) ⛔

Rounds an input _Float_ down to the nearest whole number.

Parameter: none.

Input type: _Floatish_

Output type: _Int_

Example:

```text
{{ 1.2 | floor }}
{{ 2.0 | floor }}
{{ 183.357 | floor }}
```

Outputs:

```text
1
2
183
```

## [`join`](https://shopify.github.io/liquid/filters/join/) ⛔

Combines the items of the input an array into a single string, using the parameter as a separator.

Parameter: String to be used to join array elements. Type _Text_

Input type: _Array_

Output type: _Text_

Example

```text
{{ beatles := "John, Paul, George, Ringo" | split: ", " ; }}

{{ beatles | join: " and " }}
```

Outputs:

```text
John and Paul and George and Ringo
```


## [`last`](https://shopify.github.io/liquid/filters/last/) ⛔

Returns the last item of an array, or _Null_ if the array was empty.

Parameter: none.

Input type: _Array_

Output type: _Any_ (type of last element)

Example:

```text
{{ "Ground control to Major Tom." | split: " " | last }}
```

Outputs:

```text
Tom.
```

## [`lstrip`](https://shopify.github.io/liquid/filters/lstrip/) ⛔

Removes all whitespace (tabs, spaces, and newlines) from the left side of input text. It does not affect spaces between words.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "          So much room for activities          " | lstrip }}!
```

Output

```text
So much room for activities          !
```

## [`minus`](https://shopify.github.io/liquid/filters/minus/) ⛔

Subtracts the number given as a parameter from the input number and outputs the result.

Parameter: number to be subtracted from input, type _Numeric_.

Input type: _Numeric_

Output type: _Int_ if both the input and parameter are _Int_, otherwise _Float_.

Example:

```text
{{ 4 | minus: 2 }}
{{ 16.9 | minus: 4.2 }}
{{ 183.357 | minus: 12 }}
```

Outputs

```text
2
12.7
171.357
```

## [`modulo`](https://shopify.github.io/liquid/filters/modulo/) ⛔

Returns the remainder of a division operation. The number input to the filter is divided by the number passed as a parameter.

If the input is an integer then the output is also an integer, otherwise the output is floating point.

Parameter: the divisor (must no be zero), type _Int_.

Input type: _Int_ or _Float_

Output type: _Int_ or _Float_ (same type as input)

Example:

```text
{{ 3 | modulo: 2 }}
{{ 24 | modulo: 7 }}
{{ 183.357 | modulo: 12 }}
```

Outputs

```text
1
3
3.357
```

⚠️ The Liquid documentation for this filter does not state whether the divisor must be an integer. However all the given examples use an integer divisor, implying this may be required. This is the approach taken by the _rpt_ implementation.

👀 See also the similar _rpt_ `mod` filter.

## [`newline_to_br`](https://shopify.github.io/liquid/filters/newline_to_br/) ⛔

Inserts an HTML line break (`<br />`) in front of each newline in a string.

🗒 The _Liquid_ documentation states that a newline is a `\n` character, but the _rpt_ implementation supports `\n`, `\r` & `\r\n` newline sequences, providing they are consistent throughout the text.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "Lorem\r\nIpsum\r\nDelor" | newline_to_br }}
```

Outputs

```text
Lorem<br />
Ipsum<br />
Delor
```

⚠️ As noted, this filter only works when the newline characters are consistent throughout the text. If this is not the case then the _rpt_ `replace-newlines` filter can be used to ensure newlines are consistent. For example the following placeholder replaces both the `\n` and `\r\n` newlines with `<br />\r\n`:

    {{ "Lorem\nIpsum\r\nDelor" | replace-newlines: "\r\n" | newline_to_br }}

🗒 `newline_to_br` always uses the XHTML compliant `<br />` tag. If you want to use the HTML 4 & HTML 5 `<br>` tag instead then `replace-newlines` can help once again. Use:

    {{ "Lorem\nIpsum\r\nDelor" | replace-newlines: "<br>\r\n" }}

## [`plus`](https://shopify.github.io/liquid/filters/plus/) ⛔

Adds the number given as a parameter to the input number and outputs the result.

Parameter: number to be added to input, type _Numeric_.

Input type: _Numeric_

Output type: _Int_ if both the input and parameter are _Int_, otherwise _Float_.

Example:

```text
{{ 4 | plus: 2 }}
{{ 16.0 | plus: 4.2 }}
{{ 183.357 | plus: 12 }}
```

Outputs

```text
6
20.2
195.357
```

## [`prepend`](https://shopify.github.io/liquid/filters/prepend/) ⛔

Prepends the text given as a parameter to the input and returns the result.

Parameter: text to be prepended, type _textish_.

Input type: _textish_

Output type: _Text_

Example:

```text
{{ "apples, oranges, and bananas" | prepend: "Some fruit: " }}
```

Outputs

```text
Some fruit: apples, oranges, and bananas
```

## [`remove`](https://shopify.github.io/liquid/filters/remove/) ⛔

Removes every occurrence of the substring specified in the parameter from the input string.

Parameter: text to be removed, type _Textish_

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "I strained to see the train through the rain!" | remove: "rain" }}
```

Outputs

```text
I sted to see the t through the !
```

🗒 The _Liquid_ documentation has nothing to say about whether the text to be removed is searched for case sensitively. The _rpt_ implementation assumes case is significant.

## [`remove_first`](https://shopify.github.io/liquid/filters/remove_first/) ⛔

Removes only the first occurrence of the substring specified in the parameter from the input string.

Parameter: text to be removed, type _Textish_

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "I strained to see the train through the rain!" | remove_first: "rain" }}
```

Outputs

```text
I sted to see the train through the rain!
```

🗒 The _Liquid_ documentation has nothing to say about whether the text to be removed is searched for case sensitively. The _rpt_ implementation assumes case is significant.

## [`remove_last`](https://shopify.github.io/liquid/filters/remove_last/) ⛔

Removes only the last occurrence of the substring specified in the parameter from the input string.

Parameter: text to be removed, type _Textish_

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "I strained to see the train through the rain" | remove_last: "rain" }}
```

Outputs

```text
I strained to see the train through the 
```

🗒 The _Liquid_ documentation has nothing to say about whether the text to be removed is searched for case sensitively. The _rpt_ implementation assumes case is significant

## [`replace`](https://shopify.github.io/liquid/filters/replace/) ⛔

Replaces every occurrence in input of the text in the first argument with the text in the second argument.

Parameters:

1. Text to be replaced, type _Textish_
2. Text to be used as replacement, type _Textish_

Input type: _Textish_

Output type: _Text_

Example

```text
{{ "Take my protein pills and put my helmet on" | replace: "my", "your" }}
```

Outputs

```text
Take your protein pills and put your helmet on
```

🗒 The _Liquid_ documentation has nothing to say about whether the text to be replaced is searched for case sensitively. The _rpt_ implementation assumes case is significant.

## [`replace_first`](https://shopify.github.io/liquid/filters/replace_first/) ⛔

Replaces only the first occurrence in input of the text in the first argument with the text in the second argument.

Parameters:

1. Text to be replaced, type _Textish_
2. Text to be used as replacement, type _Textish_

Input type: _Textish_

Output type: _Text_

Example

```text
{{ "Take my protein pills and put my helmet on" | replace_first: "my", "your" }}
```

Outputs

```text
Take your protein pills and put my helmet on
```

🗒 The _Liquid_ documentation has nothing to say about whether the text to be replaced is searched for case sensitively. The _rpt_ implementation assumes case is significant

## [`replace_last`](https://shopify.github.io/liquid/filters/replace_last/) ⛔

Replaces only the last occurrence in input of the text in the first argument with the text in the second argument.

Parameters:

1. Text to be replaced, type _Textish_
2. Text to be used as replacement, type _Textish_

Input type: _Textish_

Output type: _Text_

Example

```text
{{ "Take my protein pills and put my helmet on" | replace_last: "my", "your" }}
```

Outputs

```text
Take my protein pills and put your helmet on
```

🗒 The _Liquid_ documentation has nothing to say about whether the text to be replaced is searched for case sensitively. The _rpt_ implementation assumes case is significant

## [`round`](https://shopify.github.io/liquid/filters/round/) ⛔

Rounds an input _Float_ off to the nearest whole number or, if an argument is provided, to the specified number of decimal places.

Parameter: number of decimal places to round to (optional: default is 0), Type _Int_.

Input type: _Floatish_

Output type: _Int_

Example:

```text
{{ 1.2 | round }}
{{ 2.7 | round }}
{{ 183.357 | round: 2 }}
```

Output:

```text
1
3
183.36
```

## [`rstrip`](https://shopify.github.io/liquid/filters/rstrip/) ⛔

Removes all whitespace (tabs, spaces, and newlines) from the right side of input text. It does not affect spaces between words.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "          So much room for activities          " | rstrip }}!
```

Output

```text
          So much room for activities!
```

## [`split`](https://shopify.github.io/liquid/filters/split/) ⛔

Divides an input string into an array using single parameter as a separator. `split` is commonly used to convert comma-separated items from a string to an array.

Parameters: The separator, type _Text_.

Input type: _Text_

Output type: _Array_

Example:

```text
{{ beatles := "John, Paul, George, Ringo" | split: ", " }}
```

Output:

```text
["John","Paul","George","Ringo"]
```

`split` can be used to split a string into its constituent characters by passing an empty string as the parameter, for example:

```text
{{ Zaphod | split: "" }}
```

Outputs:

```text
["Z","a","p","h","o","d"]
```

## [`strip`](https://shopify.github.io/liquid/filters/strip/) ⛔

Removes all whitespace (tabs, spaces, and newlines) from both the left and right sides of input text. It does not affect spaces between words.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "          So much room for activities          " | strip }}!
```

Output

```text
So much room for activities!
```

## [`strip_newlines`](https://shopify.github.io/liquid/filters/strip_newlines/) ⛔

Removes any newline characters (line breaks) from the input string.

🗒 In the _rpt_ implementation any of the newline sequences `\n`, `\r` & `\r\n` are removed.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "Alice\r\nand\nBob"|}}
```

Outputs

```text
AliceandBob
```

## [`times`](https://shopify.github.io/liquid/filters/times/) ⛔

Multiplies the number given as a parameter by the input number and outputs the result.

Parameter: number to be multiplied by input, type _Numeric_.

Input type: _Numeric_

Output type: _Int_ if both the input and parameter are _Int_, otherwise _Float_.

Example:

```text
{{ 3 | times: 2 }}
{{ 24.7 | times: 7.3 }}
{{ 183.357 | times: 12 }}
```

Outputs

```text
6
180.31
2200.284
```
## [`truncate`](https://shopify.github.io/liquid/filters/truncate/) ⛔

Shortens a string down to the number of characters passed as the first parameter. If the specified number of characters is less than the length of the string, the text specified in the second parameter is appended to the string and is included in the character count.

The second parameter can be omitted, in which case an ellipsis is appended.

The display of any trailing characters can be avoided by passing an empty string as the second parameter.

🗒 The _Liquid_ documentation describes the default appendix as the ellipsis character (`…`), but the related example shows the default ellipsis as being composed of 3 dots (`...`). The _rpt_ implementation follows that example and uses 3 dot characters by default. The 4th line of the example below shows the true ellipsis character being used.

Example:

```text
{{ "Ground control to Major Tom." | truncate: 20 }}
{{ "Ground control to Major Tom." | truncate: 25, ", and so on" }}
{{ "Ground control to Major Tom." | truncate: 20, "" }}
{{ "Ground control to Major Tom." | truncate: 20, "…" }}
```

Outputs

```text
Ground control to...
Ground control, and so on
Ground control to Ma
Ground control to M…
```

## [`truncatewords`](https://shopify.github.io/liquid/filters/truncatewords/) ⛔

Shortens a string down to the number of words passed as the first parameter. If the specified number of words is less than the number of words in the string, the text specified in the second parameter is appended to the string.

The second parameter can be omitted, in which case an ellipsis is appended.

The display of any trailing characters can be avoided by passing an empty string as the second parameter.

🗒 The _Liquid_ documentation describes the default appendix as the ellipsis character (`…`), but the related example shows the default ellipsis as being composed of 3 dots (`...`). The _rpt_ implementation follows that example and uses 3 dot characters by default. The 4th line of the example below shows the true ellipsis character being used.

Example:

```text
{{ "Ground control to Major Tom." | truncatewords: 3 }}
{{ "Ground control to Major Tom." | truncatewords: 3, "--" }}
{{ "Ground control to Major Tom." | truncatewords: 3, "" }}
{{ "Ground control to Major Tom." | truncatewords: 3, " …" }}
```

Outputs

```text
Ground control to...
Ground control to--
Ground control to
Ground control to …
```

## [`upcase`](https://shopify.github.io/liquid/filters/upcase/) ⛔

Converts each character of text from the input into upper case.

Any type other than text is first converted to text and then processed.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "Parker Moore" | upcase }}
{{ "APPLE" | upcase }}
```

Outputs

```text
PARKER MOORE
APPLE
```

## [`url_decode`](https://shopify.github.io/liquid/filters/url_decode/) ⛔

Decodes a string that has been encoded as a URL.

Spaces are decoded correctly regardless of whether they were encoded as `+` or `%20`.

Parameters: none

Input type: _Textish_

Output type: _Text_

Example:

```text
{{ "%27Go%21%27+said+Alice" | url_decode }}
{{ "%27Stop%21%27%20said%20Bob" | url_decode }}
```

Outputs

```text
'Go!' said Alice
'Stop!' said Bob
```

## [`url_encode`](https://shopify.github.io/liquid/filters/url_encode/) ⛔

Converts any URL-unsafe characters in a string into percent-encoded characters, except that spaces are encoded into `+` signs instead of being percent-encoded.

Parameters: none

Input type: _Textish_

Output type: _Text_

```text
{{ "john@example.com" | url_encode }}
{{ "Tetsuro Takara" | url_encode }}
```

```text
john%40example.com
Tetsuro+Takara
```
