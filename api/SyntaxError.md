# SyntaxError

Syntax Errors are generated during document parsing. Recoverable errors will be
pushed to an array on the document (Document#errors). Fatal errors will be
thrown and will need to be caught.

#### syntaxerror.domain

>What part of the library raised this error

>**returns**  a Number or null

#### syntaxerror.code

>The error code

>**returns**  a Number or null

#### syntaxerror.message

>human-readable informative error message

>**returns**  a String or null

#### syntaxerror.level

>how consequent is the error

>**returns**  a Number or null

#### syntaxerror.file

>the filename

>**returns**  a String or null

#### syntaxerror.line

>the line number if available

>**returns**  a Number or null

#### syntaxerror.str1

>extra string information

>**returns**  a String or null

#### syntaxerror.str2

>extra string information

>**returns**  a String or null

#### syntaxerror.str3

>extra string information

>**returns**  a String or null

#### syntaxerror.int1

>extra number information

>**returns**  a Number or null

#### syntaxerror.column

>column number of the error or 0 if N/A

>**returns**  a Number

