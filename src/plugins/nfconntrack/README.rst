==============================================
NCOLLECTD-NFCONNTRACK(5) - File Formats Manual
==============================================

NAME
====

**ncollectd-nfconntrack** - Documentation of ncollectd's nfconntrack plugin

SYNOPSIS
========

.. parsed-literal::

    **load-plugin** nfconntrack
    **plugin** nfconntrack

DESCRIPTION
===========

The **nfconntrack** plugin collect statistics from the conntrack table reading
the file */proc/net/stat/nf_conntrack*.

SEE ALSO
========

ncollectd(1), ncollectd.conf(5)
