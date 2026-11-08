# 3.0.0
_November 8, 2026_

 * Min Java version increased from 1.6 to 1.8.
 * Component names and parameter names are now represented as `LaciToken` instances instead of strings. This fixes a [locale-related, character casing edge case](https://github.com/mangstadt/vinnie/pull/5). `LaciToken` enforces locale-safe upper/lower case conversions and case-insensitive string matching.
 * `VObjectWriter.getFoldedLineWriter()` method has been removed. To customize line folding settings, user now must create their own `FoldedLineWriter` instance and pass that into the `VObjectWriter`. To disable line folding completely, use the `VObjectWriter.withoutLineFolding()` static constructor.
 * Renamed `SyntaxStyle` enums. `OLD` is now `LEGACY`, and `NEW` is now `MODERN`.
 * Trailing escaped semicolons are no longer trimmed when writing structured and semi-structured values with "include trailing semicolons" turned off.
 * Fixed some edge case bugs related to line folding.
 * Fixed empty lines at the beginning of a stream not being skipped.

# 2.0.2
_April 7, 2018_

* Added OSGi support (see [Issue 2](https://github.com/mangstadt/vinnie/issues/2)).

# 2.0.1
_August 12, 2017_

* Folded property values encoded in quoted-printable are no longer indented (see [Issue 1](https://github.com/mangstadt/vinnie/issues/1)).

# 2.0.0
_January 8, 2017_

* Added ability to disable comma escaping in semi-structured values. Commas should not be escaped in old-style syntax, since it does not recognize multi-valued components the way new-style syntax does (see [this ticket](https://github.com/mangstadt/ez-vcard/issues/67)).

# 1.0.1
_October 8, 2016_

* Small tweaks to the validation rules:
  * Tabs are not allowed in property names under old-style syntax.
  * Non-ASCII characters are allowed in parameter values under new-style syntax.
* Javadoc improvements.

# 1.0.0
_August 30, 2016_

First release.