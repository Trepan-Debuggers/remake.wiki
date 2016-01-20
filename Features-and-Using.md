# Invocation 

Although there's a full debugger here, most of the time I can get by
using no options since normal output is a little more verbose and detailed.
When that isn't enough, I use the *--trace* or *-x* option, e.g:

    remake -x <other make options>

But if you want the full debugger, use *--debugger* or *-X*:

    remake -X <other make options>

To enter the debugger from inside a Makefile, use the built-in function *$(debugger)*. For example here is a Makefile:

    all:
    	$(debugger 'arg not used')
		echo Nothing here, move along

When GNU Make is inside the *all* target, it will make a call to the
debugger. The string after *debugger* is not used, but seems to be
needed to get parsing right.

Type `remake --help` to get a list of options. See also the "Remake home page":http://bashdb.sourceforge.net/remake/

# Comments, Tasks and Targets

You can list all of the targets defined in a makefile with the `--targets` flag, e.g.

```shellscript
   $ remake --targets
```

For automake-generated Makefiles or many projects this list can get
quite large. Some of this is due a large number of builtin targets and implicit targets. In some cases it is due to targets whose sole purpose is to record dependencies. So we define "interesting" targets as those that have commands associated with them, or are commented which is listed below. To get a list of interesting targets, use the `--tasks` flag. The flag name is taken from Ruby's Rake. 

You can comment your Makefile putting a colon (:) after the comment sign (#) for example here is a commented Makefile taking from the top-level Makefile of *remake*: 

```
#: install executables (e.g. remake)
install-exec-local:
	@if $(inst_setgid); then \
        ...

#: Check internal load average routine against 'uptime'
check-loadavg: loadavg$(EXEEXT)
	@echo The system uptime program believes the load average to be:
        ...     

#: run regression tests in tests/scripts
check-regression: tests/config-flags.pm
	@if test -f '$(srcdir)/tests/run_make_tests'; then \
```

Comments can only be one line long and the line closest to the target is used when there are several.

If you do this, then when listing the target we'll list the comment. For example:

```shellsession

    remake --tasks

    ChangeLog	# create ChangeLog fom git log via git2cl
    build	# Do what it takes to build software locally
    check	# Run all tests
    clean	# Remove OS- and platform-specific derived files.
    dist	# Create source and binary distribution
    distclean	# Remove all derived files. Like "clean" on steroids.
    install	# Install package
    test	# Same as check
```

# Profiling 

You can get timing and callgraph information for a specific *remake* run by using the `--profile` option.
When that is used, the file `callgrind.out`.*pid* is produced and this is in the file format that `valgrind --tool=callgrind` uses.
See the [callgrind manual](http://valgrind.org/docs/manual/cl-manual.html) for some information on this.

Programs that can interpret this are:

* [kcachegrind](http://kcachegrind.sourceforge.net/html/Home.html)
* [gprof2dot](http://github.com/jrfonseca/gprof2dot)
* [callgrind-annotate](http://valgrind.org/docs/manual/cl-manual.html#cl-manual.callgrind_annotate-options)

If there are other programs out there, let me know and I'll add to the list above.

To assist using *graph2dot* to produce a *png* file, I've put together a little shell script to perform a pipe to dot.
