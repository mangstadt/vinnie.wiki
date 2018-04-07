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