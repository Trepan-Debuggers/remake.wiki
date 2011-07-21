Have you ever wanted "rake tasks" for GNU Make?  That is you have some strange Makefile and you want to see the interesting targets, that you can run "make _target-name_" on? 

Well I have. So I added it. 

    remake --targets

shows a list of explicit target names that are defined by the makefile. Implicit patterns such as those that have % in them are not in this list, and built-in GNU Make default rules are not shown. As a nod to _rake_, _remake --tasks_ does the same thing but goes further and eliminates any target that doesn't have any associated commands. 

`rake` also provides a way to give descriptions to tasks that are shown with `rake -tasks`. So I've added the ability to do that in `remake` Makefiles as well. If you start a comment with `#: ` it will be used as a description for the next target. The command should be only one line long; only the last `#: ` before a command is used.

Here is an example. Consider this Makefile

    #: This is the main target
    all: 
  	echo all here

    #: test things
    check:
	echo check here

    #: Build distribution
    dist:
	echo dist here

Running `remake --tasks` gives:

    all         # This is the main target
    check       # test things
    dist        # Build distribution

Still in the list given by with `remake --tasks` are file names which are likely to be boring and those extension-matching patterns. So if you want to exclude these from the list, try: 

    remake --tasks | grep -v '\.'

The longer story is this. Inside the debugger, it is useful to see a list of locations you can stop at or set a breakpoint. This is called "info targets". Run "help info targets" for information on how to run that. 
After putting this in, I realized it might be interesting just to list the target names. So that was next added. And then I found myself running:
    
    echo "info targets name" | remake --debugger

or 
    echo "info targets tasks" | remake --X

This shows also the debugger prompts and has is a little cumbersome, so I added these options.
