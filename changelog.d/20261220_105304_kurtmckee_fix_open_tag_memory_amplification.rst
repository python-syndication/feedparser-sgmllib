Fixed
-----

*   Reduce memory usage when parsing deeply nested start tags
    by sharing one string object per tag name instead of one per open tag.
