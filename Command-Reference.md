# Command Reference

All predefined `@` commands are listed here.

## @infile

Returns an object providing details about the input text file currently being processed.

Use filters to extract detailed file information.

> If input is being read from standard input rather than a file then a special object with default string `<stdin>` will be returned.

Return type: _File_

## @now

Returns the date and time that _rpt_ was executed.

Use filters to format the date as required.

Return type: _DateTime_

## @outfile

Returns an object providing details about the output file currently being processed.

Use filters to extract detailed file information.

> If input is being written to standard output rather than a file then a special object with default string `<stdout>` will be returned.

Return type: _File_

## @pc

Returns the text of the delimiter used to close a placeholder. By default this is `}}`,

This command is provided to enable text that matches a closing delimiter to be rendered in output without being interpreted as the end of a placeholder in the input.

Return type: _Text_

## @po

Returns the text of the delimiter used to open a placeholder. By default this is `{{`,

This command is provided to enable text that matches an opening delimiter to be rendered in output without being interpreted as the start of a placeholder in the input.

Return type: _Text_

## @version

Returns the version number of the program in the standard format used for [semantic versioning](https://semver.org/).

Return type: _Text_

## @windows

Returns an object giving information about the Windows operating system on which the program is being run.

Use filters to extract various pieces of information, such as folder names, version data, etc.

The default string value is a description of the Windows version.

Return type: _Windows_