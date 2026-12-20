Fixed
-----

*   Fix self-closing tags swallowing the markup that follows.

    For example, ``<br/><a href="http://example.com/">``
    no longer treats the text up to the first ``/`` in the URL as data.

    SGML shorttag data (``<tag/data/``) can no longer contain ``<`` or ``>``.
    A ``<tag/`` that is not a shorttag is parsed as an ordinary start tag.
