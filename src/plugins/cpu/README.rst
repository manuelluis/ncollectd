======================================
NCOLLECTD-CPU(5) - File Formats Manual
======================================

NAME
====

**ncollectd-cpu** - Documentation of ncollectd's cpu plugin

SYNOPSIS
========

.. parsed-literal::

    **load-plugin** cpu
    **plugin** cpu {
        **report-guest-state** *false\|true*
        **subtract-guest-state** *false\|true*
        **report-topology** *false\|true*
    }

DESCRIPTION
===========

The **cpu** plugin collects CPU usage metrics.

The following configuration options are available:

**report-guest-state** *false\|true*
    When set to **true**, reports the “guest” and “guest_nice” CPU states.
    Defaults to **false**.

**subtract-guest-state** *false\|true*
    This option is only considered when **report-guest-state** is set to
    **true**. “guest” and “guest_nice” are included in respectively “user” and
    “nice”. If set to **true**, “guest” will be subtracted from “user” and
    “guest_nice” will be subtracted from “nice”. Defaults to **true**.

**report-topology** *false\|true*
    When set to **true** in Linux, reports the cpu topology as labels:
    *node*, *core*, *socket*, *book* and *drawer*. Defaults to
    **false**.

SEE ALSO
========

ncollectd(1), ncollectd.conf(5)
