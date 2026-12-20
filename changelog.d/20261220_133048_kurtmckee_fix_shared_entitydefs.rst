Fixed
-----

*   Stop sharing entity definitions between parser instances.

    Each parser now gets its own copy of ``entitydefs``,
    so changing it on one instance no longer affects other instances.
