How to write _hell_ scripts


NAMES
-----
By default, _hell_ scripts' names are "hellfire" or "hellbuild", but any name may be used (even "nameless script.no_extention", although it's not encouraged).


LUA
---
_Hell_ scripts are plain [Lua](http://www.lua.org/about.html) scripts. Thus, any Lua line is valid!


THE BUILD FUNCTION
------------------
The most important function in _hell_, which is half of the why this program has been born, is the __build__ (verb) function. It specifies a _build_ (noun).

The _build_ function expects one argument: a Lua table with the necessary fields.
That table must have, at least, an _input_ field (the input file name).
As the function expects only a table as argument, we can use Lua's syntatic sugar and don't write the parenthesis.

Example:
```lua
build {
    input = "hello.im_an_input"
}
```

The _build_ function uses [Builders](Builder_en) to build the inputs, which are recipes to build any kind of stuff! The _build_ function deducts the _Builder_ from the input's extention (using a _Builder_ with the same name). For example:
```lua
-- building a program written in the C language. Uses the 'c' Builder
build {
    input = "hello_world.c"
}
```

If _hell_ can't deduct the _Builder_, then the default 'copy' is used, which just copies the input files.

One can specify what _Builder_ to be used in the 'builder' field of the table, or call the _build_ function implicitly from the _Builder_:
```lua
-- using the 'builder' field. In this case, just copy the input
build {
    input = "another.c",
    builder = copy
}

-- now using the Builder. Does exactly the same as the example above
copy {
    input = "another.c"
}
```

FIELDS
------
_Hell_, when executing a _build_ call, internally extends the _Builder_ with the fields from the table (gently called, in this explanation, _T_) passed as argument to the function. The rules are simple:

- If _Builder_ has a field that _T_ doesn't, the original field is kept
- If _T_ has a field that _Builder_ doesn't, the new field is added
- If both _Builder_ and _T_ have a field with the same name, and both are from different types, the new field overrides the original
- If both _Builder_ and _T_ have a field with the same name, and both are of the type _string_
    + and the new field starts with the '!' char, the new field overrides the original (loosing the '!')
    + and the new field starts with the '&' char, the new field is contatenated to the original (loosing the '&'), separated with a whitespace
    + and the new field doesn't start with either '!' or '&', the new field overrides the original

Note that the only way to override a _string_ with another one starting with a '&' is to start it with a '!&'.


USING COMMAND LINE VARIABLES
----------------------------
As described in [the hell command](Bin_en#variables), one may define variables from the call to the `hell` command. Remember that if the variable isn't defined from the command line, it's value is `nil`. Default values can be defined with Lua's `or`:
```lua
prefix = prefix or "/usr/local"
```
Remember as well that any variable defined in the command line will be of type _string_.


THE HELL TABLE
--------------
There is a special Lua table defined, the __hell__ table. It contains the following fields:
- __outdir:__ the base directory for outputs. If specified, any output is prefixed with _outdir_
- __help:__ the script's help _string_. It's shown when calling the program with the -h|--help flag
- __os:__ table with informations about the operating system:
    + __name:__ operating system's name
    + __arch:__ processor architecture name ('x86', 'x86_64', 'ia64', 'ppc', 'arm', 'arm64', 'mips', 'unknown')
    + __prefix:__ default base directory for installs
    + __exe_ext:__ executable file's extension
    + __obj_ext:__ object file's extension
    + __shared_ext:__ shared libraries' extension
    + __dir_sep:__ directory separator char
- __utils:__ table with lots of useful functions. See [hellutils](Hellutils_en).


DEFAULT FIELDS
--------------
There are some fields that any _build_ can have, that don't deppend on the _Builder_. They are:
- __outdir:__ output directory. Overrides _hell.outdir_
- __keepDirStructure:__ keeps the exact directory structure from the root script, for example:
```lua
-- define the base output dir, that is created if non existent
hell.outdir = "build"
-- if we are in the "src/hellfire" script, this build
-- will copy the "test" file to the "build/src" directory
build {
    input = "test",
    keepDirStructure = true
}
```
- __multinput:__ runs one _build_ for each file specified in the input field, instead of only one _build_ with all the inputs
```lua
build {
    input = {'one', 'two', 'three'},
    multinput = true
}

-- this does exactly the same as above
for _, file in ipairs {'one', 'two', 'three'} do
    build {
        input = file
    }
end
```
- __echo:__ _string_ with what will be echoed when executing the _build_. If `nil`, the command itself will the echoed. It's ignored when calling _hell_ with the -v|--verbose flag.


CALLING HELL SCRIPTS
--------------------
In a _hell_ script, one can call another _hell_ script. In order to do that, use the `addHellBuild` function, or it's alias `feedHellFire`. This function receives the script name as argument, executes it, and return the script's return value, if any. It's useful when there are lots of directories in your project. For example:

__hellfire__
```lua
-- Project tree:
-- \- hellfire
-- |- src/
-- |  \- hello.c
-- |  |- there.c
-- |  |- hellfire
-- |
-- |- include/
-- |  \- foo.h
-- |  |- debug.h
-- |
-- |- luascripts
--    \- config.lua
--    |- hellfire
hell.outdir = 'build'
feedHellFire ("src/hellfire")
feedHellFire ("luascripts/hellfire")
```
__src/hellfire__
```lua
build {
    input = {'hello.c', 'there.c'},
    -- 'c' Builder uses the "includes" field: flag '-I../include'
    includes = '../include'
}
```
__luascripts/hellfire__
```lua
build {
    input = 'config.lua'
}
```

TARGETS
-------
__Targets__ are useful when we want to specify which _builds_ should be executed when calling _hell_. This is acomplished by using the __target__ function:

```lua
-- executable, written in C
exe = build {
    input = 'main.c'
}
-- shared library, also written in C
c.shared {
    input = 'lib.c'
}
-- creates the "executable" target, which only builds the executable
target ('executable', exe)
```

Thus, when calling `hell executable`, only the executable's _build_ will be called:

```
$ hell executable
hell: reading build script(s)
hell: all set, let's see what we got

gcc -o target/main.o target/main.c  -Wall -c   
gcc -o target/main target/main.o  -Wall 
```

It's also possible to list the existent targets using `hell -l`:

```
$ hell -l
hell: reading build script(s)
hell: all set, let's see what we got

hell: Listing available targets:
executable
```

By default, every _build_ is run when not specifying the _target_. If you want a target to be run only when explicitly called, use the __exclusiveTarget__ function instead.


THE INSTALL FUNCTION
--------------------
Most of the time, one might want to install what was just built by the _build system_. _Hell_'s got a special function for that: the __install__ function. This function receives as parameter a [_build_](Hell-scripts_en#the-build-function), which product will be installed, a target directory, and, optionally, file permission options (only matters on Unix systems, Windows ignores them utterly).

```lua
-- builds "myHelloWorld" from source code
myHelloWorld = build {
    input = 'helloWorld.c'
}
-- installs "myHelloWorld", result of the above build, at the "/usr/bin"
-- directory, with '755' as permissions (which, btw, is the default)
install (myHelloWorld, '/usr/bin', '755')
```

To make it possible for the user to choose where to install the build's product, target directory is lazy prefixed (get prefixed only if value isn't already) with the value from the `prefix` variable, if it exists. To choose the base directory for installation, simply call _hell_ using [command line variables](Bin_en#variables).

```lua
-- builds "myHelloWorld" from source code
myHelloWorld = build {
    input = 'helloWorld.c'
}
-- installs "myHelloWorld", result of the above build, at the "prefix/bin"
-- directory, with '755' as permissions (which is the default)
install (myHelloWorld, 'bin')
-- if we call hell specifying the prefix: `hell prefix=/usr/local`,
-- the program will be install at the "/usr/local/bin" dir
-- 
-- otherwise, `prefix' used is the default value:
--   - "/usr" on Unix systems
--   - %APPDATA% on Windows (might change)
```

If there are various _Builds_ to be installed in the same directory, one may pass a _table_ with all of them to the _install_ function.

```lua
-- build all .c files
foo = build {
    input = 'foo.c'
}
bar = build {
    input = 'bar.c'
}
baz = build {
    input = 'baz.c'
}
-- and install them all in the same directory (in this case, $prefix/bin)
install ({foo, bar, baz}, 'bin')
```

---------------
[Go home](Home)