============================================
NCOLLECTD-CONNTRACK(5) - File Formats Manual
============================================

NAME
====

**ncollectd-conntrack** - Documentation of ncollectd's conntrack plugin

SYNOPSIS
========

.. parsed-literal::

    **load-plugin** conntrack
    **plugin** conntrack

DESCRIPTION
===========

The **conntrack plugin** collects IP conntrack statistics reading the files:
*/proc/sys/net/netfilter/nf_conntrack_count* and
*/proc/sys/net/netfilter/nf_conntrack_max*.

SEE ALSO
========

ncollectd(1), ncollectd.conf(5)
