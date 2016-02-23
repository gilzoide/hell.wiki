How to use the _hell_ command


USAGE
-----
`hell [OPTIONS...] [TARGET] { build | clean | install | uninstall } [var=value]`


OPTIONS
-------
```
-f FILE|--file=FILE   -> specify build script name

-j N|--jobs=N         -> allow N jobs at once

-s|--silent           -> suppress stdout output

-v|--verbose          -> print all the commands executed, surpassing the build's 'echo' field

-l|--list-targets     -> list all available targets

-V|--version          -> print program version

-h|--help             -> show script's custom help if it exists, or the default one

-H|--help-options     -> give the options' help list

-hb BUILDER|--help-builder=BUILDER -> Show Builder's hellp

-n|--no-exec          -> don't execute commands, just print them

-F|--force            -> force all builds to be run

-t|--timer            -> show builds/installs' process time

-d|--dependency-tree  -> show target's dependency tree (not implemented yet)

-c|--clean-outdir     -> when called as `hell clean`, remove hell.outdir directly, instead of each output

-g, --debug           -> print entire stack traceback on failed asserts

-C|--ignore-cyclic-dependencies	-> Ignores cyclic dependencies, signing the following contract:
"I am aware that my build may have cyclic dependencies, and declare hell's developer innocent if my PC burns"

--                    -> stop reading command line options, storing the rest in the global `arg' variable
```


COMMANDS
--------
When calling _hell_ without the -VhH options, it expects a command to execute. The available commands are: __build__, __clean__, __install__, __uninstall__. The default command is _build_.

- build: execute the _build_ calls
- clean: remove all _build_ calls' outputs
- install: execute the _install_ calls
- uninstall: remove all _install_ calls' outputs


TARGETS
-------
When calling _hell_ without the -VhH options, it may receive a _Target_ for processing.
A _Target_ is just a regular Lua table that holds the builds to be executed, specified by the [target](Hell-scripts_en#targets) function.

If no _target_ is specified, _hell_ builds all the _build_ calls it finds.

Examples: `hell yeah clean`, `hell yeah_man`, `hell is_on_fire install`


VARIABLES
---------
When calling _hell_, one can specify variable definitions. The syntax is `var=value`, which defines a variable named "var" with the value "value".

__Important:__
- values defined this way will be strings, even "1", or "true"
- those variables are [environment](http://www.lua.org/manual/5.2/manual.html#2.2) variables, which means that values modified inside recursive scripts called with the _scope_ flag will be lost.

Example: `hell build debug=1`, `hell install prefix=/usr/local`


COMMAND LINE OPTIONS
--------------------
In Lua, command line options are available at the global variable `arg`. When parsing command line options, _hell_ pops the given options at `arg`, until it finds the `--` option. When that happens, _hell_ stops reading options, and everything that rests will be in the `arg` global variable, ready to be normally used.


SCRIPTS
-------
By default, _hell_ looks for _hell_ script files: 'hellfire' and 'hellbuild', in this order.

Although any script name can be specified with the -f|--file option.

---------------
[Go home](Home)