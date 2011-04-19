Have you ever wanted "rake tasks" for GNU Make?  That is you have some strange Makefile and you want to see the interesting targets, that you can run "make _target-name_" on? 

Well I have. So I added it. 

    remake --targets

shows a list of explicit target names that are defined by the makefile. Implicit patterns such as those that have % in them are not in this list, and built-in GNU Make default rules are not shown. As a nod to _rake_, _remake --tasks_ does the same thing but goes further and eliminates any target that doesn't have any associated commands. 

Still in the list are file names which are likely to be boring and those extension-matching patterns. So if you want to exclude these from the list, try: 

    remake --tasks | grep -v '\.'

The longer story is this. Inside the debugger, it is useful to see a list of locations you can stop at or set a breakpoint. This is called "info targets". Run "help info targets" for information on how to run that. 
After putting this in, I realized it might be interesting just to list the target names. So that was next added. And then I found myself running:
    
    echo "info targets name" | remake --debugger

or 
    echo "info targets tasks" | remake --X

This shows also the debugger prompts and has is a little cumbersome, so I added these options.
