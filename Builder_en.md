Making new _Builders_

WHAT ARE THEY
-------------
_Builders_ are rules for building a wide variety of input file types. Half of why _hell_ was created is the use of _Builders_ directly in the [_build_](Hell-scripts_en#the-build-function). For it to work nicely, _Builders_ are simple and dynamic, making them flexible and easily extendable.


MAKING BUILDERS
---------------
To make a functional _Builder_, which can be used by _build_, one just needs to use the __Builder__ function, which accepts a _table_ as argument, with the fields to be copied.

```lua
copy = Builder {}
```

COMMAND
-------
Every _Builder_ must have a command to be executed. Thus, the field `builder.cmd` must have a _string_, corresponding to its command. Empty commands `''` are not executed at all (that's how _hell_ executes _exclusiveTargets_ only when the respective _target_ is called).

Being a build rule, _Builders_ have in its command field variables to be substituted. Variables are identified by a `$`. When calling the _build_ function, _hell_ executes the variable substitution on the command for _Builder_ fields. Example:

```lua
-- `cp` command have an `input' and `output'
copy = Builder {
    cmd = 'cp $input $output'
}
-- when calling `build`, hell substitutes '$input' for 'file' and '$output' for 'output_file'
build {
    input = 'file',
    output = 'output_file',
    builder = copy
}
-- command called will be: "cp file output_file"
```

If a field to be substituted is a _table_, its values are concatenated with blanks:

```lua
-- `cp` command have an `input' and `output'
copy = Builder {
    cmd = 'cp $input $output'
}
-- when calling `build`, hell substitutes '$input' for 'file1 file2' and '$output' for 'output_dir'
build {
    input = {'file1', 'file2'},
    output = 'output_dir',
    builder = copy
}
-- command called will be: "cp file1 file2 output_dir"
```


FIELD PREPARATION
-----------------
Most of the time, fields have some preparation before they can be substituted in the command. Thinking on that, _hell_ allows _Builders_ to have prepare functions for each field, which are called by the _build_ function before command substitution.

Prepare functions are _Builder_ fields and must be called `prepare_<put here your field name>`. They receive as argument the original field value, and the input name (_input_ field). Remember, if the field doesn't exist, the argument value will be _nil_.

```lua
-- if one doesn't give output name, the input name is used
copy = Builder {
    cmd = 'cp $input $output',
    prepare_output = function (output, input)
        return output or 'copy_of_' .. input
    end
}
-- command called will be: "cp file.txt copy_of_file.txt"
build {
    input = 'file.txt',
    builder = copy
}
```

As the _input_ is used as argument for the prepare functions, its prepare function is executed before all the others. Also, for [_pipeBuilds_](Builder_en#pipe-builds) to work, the `prepare_input` function receives as arguments the _input_ field, and the _Builder_ itself.


PIPE BUILDS
-----------
Some builds might depend on some intermediary ones, which doesn't exist by themselves. Thus, one can make a _pipe_, so a _Build_ is executed before the other, producing the intermediary output necessary. This is useful, for example, for compiling C programs using object files, which are _pipeBuilds_ from the executable build.


EXTENDIND BUILDERS
------------------
_Builders_ 

EXTENDENDO BUILDERS
-------------------
_Builders_ may be extended using the `extend` method. Thus, the _Builder_ fields are extended with the fields from the table passed as argument (gently called, in this explanation, _T_). The rules are the following:

- If _Builder_ has a field that _T_ doesn't, the original field is kept
- If _T_ has a field that _Builder_ doesn't, the new field is added
- If both _Builder_ and _T_ have a field with the same name, and both are from different types, the new field overrides the original
- If both _Builder_ and _T_ have a field with the same name, and both are of the type _string_
    + and the new field starts with the '!' char, the new field overrides the original (loosing the '!')
    + and the new field starts with the '&' char, the new field is contatenated to the original (loosing the '&'), separated with a whitespace
    + and the new field doesn't start with either '!' or '&', the new field overrides the original

Note that the only way to override a _string_ with another one starting with a '&' is to start it with a '!&'.

When attributing a new _Builder_ on another _Builder_'s field, the new one is extended from the original one. This is done for modularization, when _Builders_ are alike.


HELP
----
We all need help sometimes, mainly when we are programming (writing _build scripts_ is all about programming =D). Thinking on that, _hell_ offers help for its _Builders_. You, as a good programmer, worry about the user, always wanting to help him, so just write a _string_ for your _Builder_'s `help` field, and voilà! When calling `hell -hb yourBuilderName`, _hell_ outputs the given info, and at the end the command _string_ `builder.cmd`, which is always useful.

```lua
copy = Builder {
    cmd = 'cp $input $output',
    help = [[
Copies the 'input' file to 'output'
If 'output' is not specified, uses "'copy_of_' + input" as output]],
    prepare_output = function (output, input)
        return output or 'copia_de_' .. input
    end
}
--[[ When calling `hell -hb copy`, output will be:

hell: reading build script(s)
hell: all set, let's see what we got

hell: !!! help:
"copy" Builder
Copies the 'input' file to 'output'
If 'output' is not specified, uses "'copy_of_' + input" as output
cmd: cp $input $output

Use `hell -H` for more help.
--]]
```


---------------
[Go home](Home)