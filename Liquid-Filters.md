# Liquid Filters

> ⚠️⚠️ THIS WIKI IS BEING USED TO JOT DOWN IDEAS AT PRESENT. DON'T ASSUME ANYTHING IS FIXED. ⚠️⚠️ 

⚒️  _**MORE TO COME: Check back later**_

The filters listed on this page are based on, and have similar syntax and purpose to, [Liquid](https://shopify.github.io/liquid/) filters.

> Not all liquid filters will necessarily be implemented. Those filters listed here that are not yet implemented are marked with a ⛔ symbol.

The examples included with many of the filters are copied from the Liquid documentation.

A link to the original Liquid documentation is included with each filter.

## [abs](https://shopify.github.io/liquid/filters/abs/)

⛔ Returns the absolute value of a numberish value provided on its input. If the input is not numberish then an error is reported.

Parameters: _none_

Input type: _numberish_

Output type: _Number_ (_Int_ if input was, or was converted to, _Int_ or _Float_ if input was, or was converted to,  _Float_)

Example:

```text
{{ -17 | abs }}
{{ -56.42 }}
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

## [append](https://shopify.github.io/liquid/filters/append/)

⛔ Appends the text given as a parameter to the input and returns the result.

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

## [ceil](https://shopify.github.io/liquid/filters/ceil/)

⛔ Rounds an input _Float_ up to the nearest whole number.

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

## [date](https://shopify.github.io/liquid/filters/date/)

⛔ Formats a _DateTime_ as a _Text_ value according to the format string passed as a parameter. The format string has the same syntax as [strftime](https://man7.org/linux/man-pages/man3/strftime.3.html).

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

## [downcase](https://shopify.github.io/liquid/filters/downcase/)

⛔ Converts each character of text from the input into lower case.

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

## [floor](https://shopify.github.io/liquid/filters/floor/)

⛔ Rounds an input _Float_ down to the nearest whole number.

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

## [minus](https://shopify.github.io/liquid/filters/minus/)

⛔ Subtracts the number given as a parameter from the input number and outputs the result.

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

## [plus](https://shopify.github.io/liquid/filters/plus/)

⛔ Adds the number given as a parameter to the input number and outputs the result.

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

## [prepend](https://shopify.github.io/liquid/filters/prepend/)

⛔ Prepends the text given as a parameter to the input and returns the result.

Parameter: text to be prepended, type _textish_.

Input type: _textish_

Output type: _text_

Example:

```text
{{ "apples, oranges, and bananas" | prepend: "Some fruit: " }}
```

Outputs

```text
Some fruit: apples, oranges, and bananas
```

## [round](https://shopify.github.io/liquid/filters/round/)

⛔ Rounds an input _Float_ off to the nearest whole number or, if an argument is provided, to the specified number of decimal places.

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

## [times](https://shopify.github.io/liquid/filters/times/)

⛔ Multiplies the number given as a parameter by the input number and outputs the result.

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

## [upcase](https://shopify.github.io/liquid/filters/upcase/)

⛔ Converts each character of text from the input into upper case.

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
