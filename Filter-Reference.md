# Filter Reference

> ⚠️⚠️ THIS WIKI IS BEING USED TO JOT DOWN IDEAS AT PRESENT. DON'T ASSUME ANYTHING IS FIXED. ⚠️⚠️ 

⚒️  _**MORE TO COME: Check back later**_

Data types ending in "ish" mean that either the data type or a value that can be converted to the type are accepted. For example "numberish" means either a number or something else that is then  converted to a number, say a text value or "1.5".

Note that all data types are "textish" because they can always be rendered as text. Whether that value is meaningful or not is another matter!

## abs ⛔

Returns the absolute value of a numberish value provided on its input. If the input is not numberish then an error is reported.

Parameters: _none_

Input type: _numberish_

Output type: _number_

Example (from the [Liquid docs](https://shopify.github.io/liquid/filters/abs/)):

```text
{{ -17 | abs }}
{{ 4 | abs }}
```

Outputs

```text
17
4
```

## append ⛔

Appends the text given as a parameter to the input and returns the result.

Parameter: text to be appended, type _textish_.

Input type: _textish_

Output type: _text_

Example (from the [Liquid docs](https://shopify.github.io/liquid/filters/append/)):

```text
{{ "/my/fancy/url" | append: ".html" }}
```

Outputs

```text
/my/fancy/url.html
```

## sink ⛔

Swallows all its input and returns an empty string. Aimed for use with some special filters that create side affects where no output is required.

Input type: _anything_

Output type: _null_
