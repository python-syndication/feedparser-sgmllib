Fixed
-----

*   Fix non-ASCII end tags closing unrelated ASCII start tags.

    For example, ``</K>`` (using KELVIN SIGN) no longer closes ``<k>``.
