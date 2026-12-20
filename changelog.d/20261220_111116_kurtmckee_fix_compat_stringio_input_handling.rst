Fixed
-----

*   Match ``io.StringIO`` input handling on Python 3.10 and 3.11.

    Lone surrogates no longer raise ``UnicodeEncodeError``,
    and non-string input raises ``TypeError`` instead of ``AttributeError``.
