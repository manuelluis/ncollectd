======================================
NCOLLECTD-DMI(5) - File Formats Manual
======================================

NAME
====

**ncollectd-dmi** - Documentation of ncollectd's dmi plugin

SYNOPSIS
========

.. parsed-literal::

    **load-plugin** dmi
    **plugin** dmi

DESCRIPTION
===========

The **dmi** plugin collects DMI information that is found at
*/sys/class/dmi/id*: “BIOS”, “Base Board”, “Chassis”, and “System Information”
sections.

SEE ALSO
========

ncollectd(1), ncollectd.conf(5)
