Breaking changes
----------------

*   Rename the undocumented ``SGMLParser.stack`` attribute to ``_stack``
    to indicate that it is not part of the public API.

    feedparser's code does not rely on this attribute,
    so this change will not result in a major version release.

Fixed
-----

*   Fix quadratic CPU usage when parsing many end tags after deeply nested start tags.
