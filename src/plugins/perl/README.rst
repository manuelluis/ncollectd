=======================================
NCOLLECTD-PERL(5) - File Formats Manual
=======================================

NAME
====

**ncollectd-perl** - Documentation of ncollectd's perl plugin

SYNOPSIS
========

.. parsed-literal::

    **load-plugin** perl
    **plugin** perl {
        **include-dir** */path/to/perl/modules*
        **base-name** *name*
        **enable-debugger** *package*
        **load-plugin** *Module::Name*
        **plugin** *name* {
            ...
        }
    }

DESCRIPTION
===========

The **perl** plugin embeds a Perl interpreter into ncollectd and provides an
interface to ncollectd's plugin system. This makes it possible to write
plugins for ncollectd in Perl.

The interface is the **NCollectd** module, which has the same object model as
the **ncollectd** module of the python plugin, see ncollectd-python(5). The
module is built into the plugin: it is implemented in C and it does not need
any Perl module, there is no ``NCollectd.pm`` file.

Available configuration options:

**include-dir** */path/to/perl/modules*
    Prepends */path/to/perl/modules* to the ``@INC`` array. This is the same
    as using the ``-I`` command line option or ``use lib`` in the source code.
    Please note that it only has effect on modules loaded after this option.
    You can use multiple **include-dir** lines to add more than one directory.

**base-name** *name*
    Prepends *name*\ **::** to all the module names loaded after this option.
    This is provided for convenience to keep module names short.

**enable-debugger** *package*
    Run ncollectd under the control of the Perl source debugger. If *package*
    is not the empty string, control is passed to the debugging, profiling, or
    tracing module installed as Devel::*package*. A comma-separated list of
    options may be specified after the "=" character. Please note that you may
    not leave out the *package* option even if you specify **""**. This is
    the same as using the ``-d:Package`` command line option. It has no effect
    if it is used after **load-plugin**.

    See **perldebug** for detailed documentation about debugging Perl.

    This option does not prevent ncollectd from daemonizing, so you should
    start ncollectd with the ``-f`` command line option. Else you will not be
    able to use the command line driven interface of the debugger.

**load-plugin** *Module::Name*
    Loads the Perl module *Module::Name*, this does the same as ``require``
    would do in a Perl program. If your module is not found, be sure its
    directory is in ``@INC``, you can prepend directories to ``@INC`` using
    the **include-dir** configuration option. As a side effect, the first
    occurrence of this option causes the Perl interpreter to be initialized.

**plugin** *name*
    This block may be used to pass on configuration settings to a Perl module.
    The configuration is converted into an instance of the **NCollectd::Config**
    class which is passed to the registered configuration callback. See below
    for details about the **NCollectd::Config** class and how to register
    callbacks.

    The *name* identifies the callback. It is used literally and independent
    of the **base-name** setting.

STRINGS
=======

The strings are passed between Perl and ncollectd as bytes, and ncollectd uses
UTF-8. The strings received from ncollectd are byte strings, use
``utf8::decode`` if you need character strings. The character strings passed to
ncollectd must be encoded with ``utf8::encode`` if they are not already UTF-8
encoded byte strings, for example when they are decoded from a file or they
are literals of a source file with ``use utf8``. These strings must not
contain a NUL character.

WRITING YOUR OWN PLUGINS
========================

Writing your own plugins is quite simple. ncollectd manages plugins by means
of **dispatch functions** which call the appropriate **callback functions**
registered by the plugins. Any plugin basically consists of the implementation
of these callback functions and initializing code which registers the
functions with ncollectd. See the section **EXAMPLES** below for a really
basic example. The following types of **callback functions** are known to
ncollectd (all of them are optional):

**configuration functions**
    These are called during configuration if an appropriate **plugin** block
    has been encountered. It is called once for each **plugin** block which
    matches the name of the callback as provided with the ``register_config``
    function - see below.

**init functions**
    These are called once after loading the module and before any calls to the
    read and write functions. It should be used to initialize the internal
    state of the plugin (e. g. open sockets, ...).

**read functions**
    These are used to collect the actual data. It is called once per interval
    (see the **interval** configuration option of ncollectd). Usually it will
    call the ``dispatch`` method of a **NCollectd::MetricFamily** object to
    dispatch the metrics to ncollectd which will pass them on to all
    registered **write functions**. If this function dies the plugin will be
    skipped for an increasing amount of time until it returns normally again.

**write functions**
    These are used to write the dispatched values. It is called once for every
    metric family that was dispatched by any plugin.

**log functions**
    These are used to pass messages of plugins or the daemon itself to the
    user.

**notification function**
    These are used to act upon notifications. In general, a notification is a
    status message that may be associated with a data instance.

**shutdown functions**
    These are called once before the daemon shuts down. It should be used to
    clean up the plugin (e.g. close sockets, ...).

The values returned by the callback functions are ignored. Any function
(except log functions) may die in case of errors, the error will be passed on
to the user using ncollectd's logging mechanism. If a log callback dies the
error will be printed to standard error instead.

See the documentation of the various **register\_** functions in the section
**FUNCTIONS** below for the number and types of arguments passed to each
**callback function**. This section also explains how to register **callback**
**functions** with ncollectd.

To enable a module, copy it to a place where Perl can find it (i. e. a
directory listed in ``@INC``) just as any other Perl module and add an
appropriate **load-plugin** option to the configuration file. After restarting
ncollectd you're done.

CLASSES
=======

The following classes are used to pass values between the Perl plugin and
ncollectd.

The objects are blessed hash references, and every member of a class has an
accessor method with the same name: ``$object->member`` returns the member and
``$object->member($value)`` checks and sets it. The members can also be
accessed directly, i.e. ``$object->{member}``, but then the values are only
checked when they are dispatched. The members that are hash or array
references can be modified in place, i.e.
``$metric->labels->{name} = 'value'``.

The objects are created with the ``new`` class method, its arguments are the
members of the class in the documented order, as in the python plugin. An
undefined optional argument is the same as an omitted one.

The conversion of an object to a string shows its class and members, which is
useful for debugging. The classes can be derived in Perl with ``@ISA``.

**NCollectd::Error**
    This is an exception. If any Perl callback dies with an object of this
    class it will still be treated like an error by ncollectd, but it will be
    logged as a warning instead of an error.

    ::

            die NCollectd::Error->new("message");

    **message**
        The message of the error, it is also the conversion of the object to a
        string.

**NCollectd::Config**
    The Config class is an object which keeps the information provided in the
    configuration file. The array of children keeps one entry for each
    configuration option. Each such entry is another Config instance, which
    may nest further if nested blocks are used.

    ::

            NCollectd::Config->new(key[, parent][, values][, children])

    This represents a piece of ncollectd's config file. It is passed to
    modules with config callbacks (see ``register_config``) and is of little
    use if created somewhere else.

    **key**
        This is the keyword of this item, i.e. the first word of any given
        line in the config file. It will always be a string.

    **parent**
        This is the parent of this item, it is undefined for the root of the
        configuration tree. It is a weak reference: it is undefined if the
        parent is freed.

    **values**
        This is a reference to an array (which might be empty) of all values,
        i.e. words following the keyword in any given line in the config file.

        Every item in this array will be either a string, a number or a
        boolean, depending on the contents of the configuration file.

    **children**
        This is a reference to an array of child nodes. For most nodes this
        will be empty. If this node represents a block instead of a single
        line of the config file it will contain all nodes in this block.

**NCollectd::Metric**
    This is the base class of all the metrics.

    ::

            NCollectd::Metric->new([labels][, time][, interval])

    **labels**
        It has to be a hash reference of numbers, strings or booleans. The
        undefined values are ignored.

    **time**
        This is the Unix timestamp of the time this metric was read. For
        dispatching metrics this can be set to zero which means "now".

    **interval**
        The interval is the timespan in seconds between two submits for the
        same metric. If this member is set to zero, the default value as
        specified in the config file will be used (default: 10).

**NCollectd::MetricUnknownDouble**
    ::

            NCollectd::MetricUnknownDouble->new(value[, labels][, time][, interval])

    **value**
        A floating point number.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricUnknownLong**
    ::

            NCollectd::MetricUnknownLong->new(value[, labels][, time][, interval])

    **value**
        A signed 64 bit integer.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricGaugeDouble**
    ::

            NCollectd::MetricGaugeDouble->new(value[, labels][, time][, interval])

    **value**
        A floating point number.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricGaugeLong**
    ::

            NCollectd::MetricGaugeLong->new(value[, labels][, time][, interval])

    **value**
        A signed 64 bit integer.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricCounterDouble**
    ::

            NCollectd::MetricCounterDouble->new(value[, labels][, time][, interval])

    **value**
        A positive floating point number.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricCounterULong**
    ::

            NCollectd::MetricCounterULong->new(value[, labels][, time][, interval])

    **value**
        An unsigned 64 bit integer.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricInfo**
    ::

            NCollectd::MetricInfo->new(info[, labels][, time][, interval])

    **info**
        A hash reference of numbers, strings or booleans, like the labels.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricStateSet**
    ::

            NCollectd::MetricStateSet->new(set[, labels][, time][, interval])

    **set**
        A hash reference with the name of every state and if it is enabled,
        i.e. ``{ starting => 0, running => 1 }``.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricSummary**
    ::

            NCollectd::MetricSummary->new(sum, count, quantiles[, labels][, time][, interval])

    **sum**
        The sum of all the values.

    **count**
        The number of values.

    **quantiles**
        An array reference of ``[quantile, value]`` pairs.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricHistogram**
    ::

            NCollectd::MetricHistogram->new(sum, buckets[, labels][, time][, interval])

    **sum**
        The sum of all the values.

    **buckets**
        An array reference of ``[counter, maximum]`` pairs, from the bucket
        with the highest maximum (\ ``"inf"``) to the lowest one. Each bucket
        counts the values less than or equal to its maximum.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricGaugeHistogram**
    ::

            NCollectd::MetricGaugeHistogram->new(sum, buckets[, labels][, time][, interval])

    **sum**
        The sum of all the values.

    **buckets**
        See **NCollectd::MetricHistogram**.

    **labels**
        See **NCollectd::Metric**.

    **time**
        See **NCollectd::Metric**.

    **interval**
        See **NCollectd::Metric**.

**NCollectd::MetricFamily**
    ::

            NCollectd::MetricFamily->new(name, type[, help][, unit][, metrics])

    Methods defined here:

    **append**\ (*metric* \| [*metric*, ...], ...)
        Appends the metrics to the family, the metrics can be given in a list
        or in array references. The class of the metrics must match the type
        of the family.

    **dispatch**\ ([*time*])
        Dispatches the metrics of the family to the ncollectd process, then
        the metrics of the family are removed.

    Members:

    **name**
        The name of this metric family.

    **type**
        The type of this metric family, it can not be modified. Compare to
        **METRIC_UNKNOWN**, **METRIC_GAUGE**, **METRIC_COUNTER**,
        **METRIC_STATE_SET**, **METRIC_INFO**, **METRIC_SUMMARY**,
        **METRIC_HISTOGRAM** or **METRIC_GAUGE_HISTOGRAM**.

    **help**
        A brief description of the metric family.

    **unit**
        The unit of the metrics.

    **metrics**
        An array reference of the metrics.

**NCollectd::Notification**
    A notification is an object defining the severity and message of the
    status message as well as an identification of a data instance.

    ::

            NCollectd::Notification->new(name[, severity][, time][, labels][, annotations])

    The Notification class is a wrapper around the ncollectd notification. It
    can be used to notify other plugins about bad stuff happening.
    Notifications can be dispatched at any time and can be received with
    ``register_notification``.

    Methods defined here:

    **dispatch**\ ()
        Dispatches the notification to the ncollectd process.

    Members:

    **name**
        Name of the notification.

    **severity**
        The severity of this notification, the default is **NOTIF_FAILURE**.
        Assign or compare to **NOTIF_FAILURE**, **NOTIF_WARNING** or
        **NOTIF_OKAY**.

    **time**
        The Unix timestamp of the notification, zero means "now".

    **labels**
        A hash reference like the labels of the metrics.

    **annotations**
        A hash reference like the labels of the metrics.

FUNCTIONS
=========

The following functions of the **NCollectd** package provide the interface to
ncollectd.

**register\_\***\ (*callback*\ [, *data*][, *name*]) -> *identifier*
    There are seven different register functions to get callback for seven
    different events. With one exception all of them are called as shown
    above.

    *callback*
        Is a code reference, or the name of a subroutine, that will be called
        every time the event is triggered. If the name is not fully qualified
        the subroutine is looked up in the package of the caller.

    *data*
        Is an optional value that will be passed back to the callback
        function, as its last argument, every time it is called. If you omit
        this parameter, or it is undefined, no value is passed back to your
        callback, not even undef.

    *name*
        Is an optional identifier for this callback. The default name is the
        name of the package where the callback was defined. Every callback
        needs a unique identifier, so if you want to register the same
        callback multiple times in the same module you need to specify a name
        here. Otherwise it's safe to ignore this parameter.

    *identifier*
        Is the full identifier assigned to this callback: **perl/**\ *name*.

    These functions are called in the various stages of the daemon (see the
    section **WRITING YOUR OWN PLUGINS** above) and are passed the following
    arguments:

    **register_config**
        The only argument passed is a **NCollectd::Config** object. See above
        for the layout of this data type. Note that you cannot receive the
        whole config files this way, only **plugin** blocks inside the perl
        configuration block. Additionally you will only receive blocks where
        the name of your callback matches the name of the block.

    **register_init**
        The callback will be called without arguments.

    **register_read**\ (*callback*\ [, *interval*][, *data*][, *name*]) -> *identifier*
        This function takes an additional parameter: *interval*. It
        specifies the time in seconds between calls to the callback function.

        The callback will be called without arguments.

    **register_shutdown**
        The callback will be called without arguments.

    **register_write**
        The callback function will be called with one argument passed, which
        will be a **NCollectd::MetricFamily** object. For the layout of
        **NCollectd::MetricFamily** see above.

    **register_log**
        The arguments are *severity* and *message*. The severity is an
        integer and small for important messages and high for less important
        messages. The least important level is **LOG_DEBUG**, the most
        important level is **LOG_ERROR**. In between there are (from least to
        most important): **LOG_INFO**, **LOG_NOTICE**, and **LOG_WARNING**.
        *message* is simply a string **without** a newline at the end.

        The messages logged by a log callback are not passed to the log
        callbacks. If the message is logged while the Perl interpreter is used
        by another thread, it is passed to the log callbacks when the
        interpreter is released.

        If this callback dies the error will **not** be logged. It will just
        be printed to the standard error, which usually means silently
        ignored.

    **register_notification**
        The only argument passed is a **NCollectd::Notification** object. See
        above for the layout of this data type.

**unregister\_\***\ (*identifier*)
    Removes a callback from ncollectd's internal list of callback functions.
    Every **register\_\*** function has an **unregister\_\*** function.
    *identifier* is either the string that was returned by the register
    function or a code reference. The identifier will be constructed in the
    same way as for the register functions.

**error**, **warning**, **notice**, **info**, **debug**\ (*message*, ...)
    Log a message with the specified severity. The arguments are concatenated.

CONSTANTS
=========

The following constants are defined in the **NCollectd** package:

**LOG_ERROR**, **LOG_WARNING**, **LOG_NOTICE**, **LOG_INFO**, **LOG_DEBUG**
    The severities of the log messages.

**NOTIF_FAILURE**, **NOTIF_WARNING**, **NOTIF_OKAY**
    The severities of the notifications.

**METRIC_UNKNOWN**, **METRIC_GAUGE**, **METRIC_COUNTER**, **METRIC_STATE_SET**, **METRIC_INFO**, **METRIC_SUMMARY**, **METRIC_HISTOGRAM**, **METRIC_GAUGE_HISTOGRAM**
    The types of the metric families.

EXPORTS
=======

By default no symbols are exported, the functions and constants can be used
with their fully qualified names, i.e. ``NCollectd::register_read`` and
``NCollectd::METRIC_GAUGE``. The ``use NCollectd`` statement can import any
function or constant by its name, or the following groups of them:

**:all**
    All the functions and constants.

**:register**
    The **register\_\*** and **unregister\_\*** functions.

**:log**
    The log functions and the **LOG\_\*** constants.

**:metric**
    The **METRIC\_\*** constants.

**:notif**
    The **NOTIF\_\*** constants.

EXAMPLES
========

Any Perl module will start similar to:

::

        package Load;

        use strict;
        use warnings;

        use NCollectd qw(:all);

A very simple read function might look like:

::

        sub load_read
        {
            open(my $fh, "<", "/proc/loadavg") or die "Cannot open file: $!";
            my @load = split(/\s+/, <$fh>);
            close($fh);

            my $fam = NCollectd::MetricFamily->new("system_load", METRIC_GAUGE,
                                                   "System load averages");
            $fam->append(NCollectd::MetricGaugeDouble->new($load[0], {duration => "1m"}));
            $fam->append(NCollectd::MetricGaugeDouble->new($load[1], {duration => "5m"}));
            $fam->append(NCollectd::MetricGaugeDouble->new($load[2], {duration => "15m"}));
            $fam->dispatch();
        }

A very simple write function might look like:

::

        sub gauge_write
        {
            my ($fam) = @_;

            return if $fam->type != METRIC_GAUGE;

            print "# TYPE ", $fam->name, " gauge\n";
            print "# HELP ", $fam->name, " ", $fam->help, "\n" if defined $fam->help;
            for my $metric (@{$fam->metrics}) {
                my $labels = $metric->labels;
                my $set = join(",", map { "$_=\"$labels->{$_}\"" } sort keys %$labels);
                printf("%s{%s} %.15g %d\n", $fam->name, $set, $metric->value,
                       $metric->time * 1000);
            }
        }

To register those functions with ncollectd:

::

        register_read(\&load_read);
        register_write(\&gauge_write);

        1;

See the section **CLASSES** above for a complete documentation of the data
types used by the read and write functions.

CAVEATS
=======

ncollectd is heavily multi-threaded, but there is only one Perl interpreter:
like the Python interpreter, it can only run the callbacks of one thread at a
time, and a callback that takes a long time delays the callbacks of the other
threads. The data is shared between all the callbacks, there is no need to use
the ``threads::shared`` module, and the ``threads`` module must not be used.

Do not call ``exit`` from a callback, it ends the ncollectd process. Use ``die``
to report errors.

Each module is usually only loaded once and kept in memory for performance
reasons. Therefore, END blocks are only executed once when ncollectd shuts
down. You should not rely on END blocks anyway - use **shutdown functions**
instead.

The perl plugin exports the internal API of ncollectd which is considered
unstable and subject to change at any time. We try hard to not break backwards
compatibility in the Perl API during the life cycle of one major release.
However, this cannot be guaranteed at all times. Watch out for warnings
dispatched by the perl plugin after upgrades.

SEE ALSO
========

ncollectd(1), perl(1), ncollectd-python(5), ncollectd.conf(5)
