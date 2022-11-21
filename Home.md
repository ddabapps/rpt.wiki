# Welcome to the _rpt_ wiki

This is the home of documentation for _rpt_.

## Overview

_rpt_ is a command line utility that recursively replaces placeholders in a text document with values assigned to the placeholders.

A placeholder, by default, takes the form `<%name%>` where `name` uniquely identifies the place holder. `name` has the form

```text
<name> ::= ['@' | '$'] <alpha-char> { <alpha-numeric-char> | '-' | '_' }
<alpha-char> := any alphabetic character
<alpha-numeric-char> := <alpha-char> | <digit>
<digit> ::= any digit from 0 to 9.
```

I.e. `name` optionally starts with a `@` or a `$`. Next there must be a letter. This is optionally followed by a sequence of letters, digits, dashes or underscores.

A name has a different meaning depending on the first character:

* Names starting with an alphabetic character are user defined. Values are associated with the placeholder by the user, usually from a file, and the placeholder is replaced by that value.
* Names starting with `@` are predefined by _rpt_. It is an error to specify an `@` name that is not understood by _rpt_. At run time the placeholder is replaced by a predefined value.
* Names starting with '$' are followed by the name of an environment variable. At run time the placeholder is replaced by the value of the environment variable. If the environment variable is not defined then the placeholder is replaced by an empty string.

_rpt_ is recursive in that the text that replaces a placeholder can contain zero or more other placeholders. Circular references are not permitted.
