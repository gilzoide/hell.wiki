_Hell_'s utility belt

HOW TO ACCESS
-------------
Every utility function provided by _hell_ are in the __utils.lua__ source file, well documented (maybe even more updated then this wiki page). They are available in the `utils` global _table_, also available in `hell.utils`.

Help yourself and use them, create new ones, and complain if necessary ;-)


WHAT DO THEY DO
---------------
Each function, how to use and what do they do.

- __changeExtension__
  + Change `file`'s extension to `extension`
  + parameters:
    * extension: _string_ with the new extension. Removes extension if empty `''`
    * file: _string_ with the file name. If it doesn't yet have an extension, it will be appended
  + return: `file` with the new `extension`
- __cloneTable__
  + Creates a _table_ with the same fields as the one passed as argument, (_shallow copy_)
  + parameters:
    * src: source _table_
  + return: copy of `src`
- __concat__
  + Concatenate every value in the argument separated by `sep` if it's a _table_, or the value inaltered
  + parameters:
    * t: the _table_ to have its values concatenated, or any other value
    * sep: separator to be used. Default: blank space `' '`
  + return: concatenation result
- __curry__
  + Apply parcially the extra arguments to the given function `func`. This is a functional programming technique
  + parameters:
    * func: function on which to apply partially the arguments
    * ... : variable arguments to be bound to `func`
  + return: a new function which, when called, calls `func` with the given arguments fixed as first arguments
- __fmap__
  + Maps a function `f` to a value `t` or each of `t` _table_'s fields. The function is applied only to the numerical fields of the _table_, like a vector. This is also a functional programming technique
  + parameters:
    * f: function to be applied to `t`
    * t: a lone target value to the `f` function, or a _table_ with the target fields. If `force_table` is on, if `t` is a value other then a _table_, it'll be encapsulated in a _table_
    * force_table: boolean sinalizing if the output needs to be a _table_. Default: `false`
  + return: if `t` is not a _table_, the return from applying `f` to `t` or the previous in a _table_ if `force_table` is `true`, or a new _table_ with the results of `f` applied to each numeric field of `t`
- __getNestedField__
  + Searches for a field named `field` recursively inside _table_ `t`, looking into inner _tables_ for each `.` character found
  + parameters:
    * field: field name to be searched. May contain any number of `.` chars for inner _tables_
    * t: source _table_, where `field` will be searched
  + return: field value, or `nil` if `field` isn't found
- __getOption__
  + Returns the value of a command line option `opt`. Remember that if the options doesn't exist in _hell_, return will always be `nil`
  + parameters:
    * opt: command line option name
  + return: option value
- __getRootPath__
  + return: root build script's path
- __getVersion__
  + return: _string_ with the current program version
- __getcwd__
  + return: _string_ containing the absolute path to current working directory (just like POSIX `getcwd`)
- __glob__
  + Look for files with name matching `pattern` from current directory, using internally the POSIX `glob` function
  + parameters:
    * pattern: pattern to be looked for
  + return: _table_ with the found names, may be empty
- __id__
  + parameters:
    * arg: the argument, which will just be returned
  + return: the argument inaltered, useful with `fmap` to ensure a value is a _table_ `certainlyATable = utils.fmap (utils.id, t, true)`
- __lazyPrefix__
  + Prefix a _string_, if it isn't already prefixed by `prefix`
  + parameters:
    * prefix: the desired prefix
    * str: source _string_, the one which should be prefixed by `prefix`
  + return: `str` intact or prefixed with `prefix`
- __makePath__
  + Builds a path with directory and file names, separating them by `/` or `\`, depending on the host operating system
  + parameters:
    * ... : directories to be joined by `hell.os.dir_sep`
  + return: _string_ with the joined path
- __makeRelative__:
  + Makes a relative path between `base` and `path`, using its path separators `/`. The algorithm:
    * ignores `./` paths
    * ignores `base`, if `path` is already prefix by `base` (yup, __lazyPrefix__)
    * if a `../` is found, pops a path, if possible
  + parameters:
    * base: base path
    * path: path to be processed
  + return: relative path between `base` and `path`
- __prefix__
  + Prefix a _string_ with `prefix`
  + parameters:
    * prefix: prefix to be used
    * str: target _string_
  + return: `str` prefixed with `prefixo`
- __recursiveGlob__
  + Executes `utils.glob` calls with the given `pattern` recursively on each subdirectory found from `base` directory. __WARNING__: this function doesn't detect circular links, which may lead to an infinite loop!
  + parameters:
    * pattern: wanted pattern, following the `utils.glob`'s rules
    * base: base directory, from which the pattern will be searched
  + return: _table_ with the found file names, which may be empty
- __shell__
  + Executes a extern command line, return it's output (_stdout_)
  + parameters:
    * command: command to be executed
    * showErros: boolean signalizing if error messages (_stderr_) should be considered
  + return: _string_ with `command`'s output or `nil` if there is no output at all
- __subst__
  + Executes the variable substitution in `str` using `t` _table_'s fields, used in the [variable substitution in _Builders_' command](Builder_en#command). If a field value is `nil`, the substituted value will be an eempty _string_ `''`. It is possible to escape the variable identifier `$` using another `$`
  + parameters:
    * str: _string_ which will have its variables substituted
    * t: _table_ with the fields used in the variable substitution
  + return: _string_ with the substituted values
- __takeDirectory__
  + Extracts `path`'s base directory
  + parameters:
    * path: path to have the directory extracted
  + return: _string_ with the directory
- __takeFilename__
  + Extracts `path`'s file name
  + parameters:
    * path: path to have the file name extracted
  + return: _string_ with the file name

---------------
[Go home](Home)
