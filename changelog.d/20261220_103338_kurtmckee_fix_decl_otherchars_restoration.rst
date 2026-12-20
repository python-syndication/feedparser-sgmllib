Fixed
-----

*   Fix parsing of declarations containing ``=`` after a DOCTYPE.

    Previously, an unquoted equals sign in a non-DOCTYPE declaration
    that appeared after a DOCTYPE raised ``SGMLParseError``.
    For example, ``<!DOCTYPE html><!FOO a=b>`` failed to parse.
