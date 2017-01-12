# Getting the list of command line options

Enter an option ferret does not understand to get the list, like `-h`:

    ferret [options] [base_dir]
       --init  <base_dir>      write new file db, <base_dir> must contain build directory, compile mode is DEBUG
       -M <mode> <base_dir>    init with compile mode <mode>
       -p <n>                  use <n> processors, default is 1
       --stop                  stop on first error, default is ignore
       --deep                  follow dependencies of shared libraries
       --prop <properties>     use <properties> file when init, default is build/build_$HOSTNAME.properties
       --proj <project_dir>    use <project_dir> as root node, default is build (using build/project.xml)
       -q                      quick mode, build project of the sub directory only
       -c                      full clean
       --eclean                object/library/executable clean
       --oclean                object only clean
       -d <n>                  recursion depth of <n> during clean, default is maximum
       --ignhdr                write a list of headers to ignore
       --scfs                  support crappy file systems, having imprecise time stamps
       -t <target>             build only <target> (can be comma separated list), default is all
       --make                  write Makefile
       --html                  write HTML directory containing depedency structure
       --info                  show info level messages
       -v,-vv,-vvv             verbosity, more verbosity, incredible verbosity
       --times                 show various time consumptions

# Options list

## No Option given

Ferret will just start the build. You have to do `--init` first if you have just checked out a tree
or modified the project XML structure. The compile mode used is the last one
that has being set, see `-M` option below.

During the build you can [see the progress](Build-HTML-output) here. Output
is also saved in `last_run.txt`.

## `--init  <base_dir>`

Initialize ferret by rooting the base directory. The directory `<base_dir>/build` must
exist and contain a start [project XML file](Project-config-files), a [platform XML file](Platform-config)
and a [build properties file](Build-properties-configuration).

The option is sticky, since the `<base_dir>/ferret_db` directory tells ferret where the base
directory is. Default compile mode used is "DEBUG".

I suggest combining `--init` with `--info` to see info level messages during init.

As an init run also creates/updates all dependency files, it might be a good idea
to parallelize dependency file generation using the `-p <n>` option, when doing
init the first time with a large source tree.

Note that an init run is not(!) a clean run. None of the files that have been generated
during init or build are deleted (including the *.d files).

## `-M <mode> <base_dir>`

Initialize ferret by rooting the base directory while also switching the compile mode ("DEBUG", "RELEASE",...).
For compile modes see the [platform XML file](Platform-config) page. Regarding the
`<base_dir>/build` directory see `--init` option above. `-M` implies `--init`.

The option is sticky due to the reason given for the `--init` option above and because the
compile mode is saved in the ferret db. 

Build properties option: FERRET_M, Value: value string from compile_mode tag in platform_$HOSTNAME.xml

## `-p <n>`

Use \<n\> processors. More is not necessarily better. I'd recommend to not using more
than 2 to 4 than available (this includes SMT aka hyper threading). For example: 4 physical
cores with SMT, use 4*2+2 = 10 for \<n\>.

Default: 1

Build properties option: FERRET_P, possible value: 1..24

## `--stop`

Stop on first error. Useful together with `-p 1`when working interactive.

Default: N

Build properties option: FERRET_STOP, possible value: Y or N

## `--deep`

In deep mode, ferret will build all targets anew that are dependend on a shared library.
This is typically not needed if a .c/.cpp file changes that belongs to a shared library.

Default: N

Build properties option: FERRET_DEEP, possible value: Y or N

## `--prop <properties>`

Use \<properties\> file. This option only makes sense, when either `--init`
or `-M` are also being used. See [build properties](Build-properties-configuration).

This option is sticky, since the build properties file path is saved in the ferret db.

## `--proj <project_dir>`

Use \<project_dir\>/project.xml as root (=start) node. Only project XML nodes that are reachable
from this one will be considered. Using this option will switch automagically to init mode
if needed.

Using the `-q` option (see below) is like using this option with \<project_dir\> specifying
the corresponding sub directory.

## `-q`

Quick mode, build the project of the sub directory only. Normally when you are
inside the tree and invoke ferret, ferret will climb the directory structure
upwards until it finds the `ferret_db` directory. Our ferret will then build
everything. If `-q` is set, it will only build that project that belongs to
the directory from where ferret was called.

## `-c`

Clean all output generated by a build.

## `--eclean`

Clean objects, libraries and executables files only.

## `--oclean`

Clean object files only.

## `-d <n>`

The recursion depth of \<n\> during clean. This cleans starting from a target specified
using `-t` upwards, traversing at most \<n\> levels up in the dependency graph.

Default: Maximum.

## `--ignhdr`

Write a list of headers to ignore to a file named `ferret_ignhdr`. Without
this list ferret warns you about headers located out of the tree again and again
(like stdio.h or vector).

Ferret considers all source files with unmet dependencies "unsatisfied" as long
as either the missing header is listed in the `ferret_ignhdr` list or is present
is the tree. This means that ferret will check again and again
if dependencies of unsatisfied files can be found, so for a larger tree `--ignhdr`
prevents these unnecessary checks.

Use `--ignhdr` only *once* and use it wisely. Typically only a single time when setting up the
project. Using `--ignhdr` every time you call ferret will break the dependency analysis.

## `--scfs`

Support crappy file systems, having imprecise time stamps. Typically NFS. Proper
file systems have a milli second or better resolution.

Default: N

Build properties option: FERRET_SCFS, possible value: Y or N

## `-t <target>`

Build only \<target\> (can be comma separated list). A target can be anything
created during the build.

Default: all targets

## `--make`

Write out a Makefile for make. This in _only_ useful for benchmarking against make.
Ferret builds as fast as make. But only if make has a _global_ Makefile like the one
generated by this option, otherwise ferret is _much_ faster. Hence using ferret only to
create a Makefile does not make much sense. It is not guaranteed that a build using make exhibits
the exact same behaviour compared to what ferret does.

## `--html`

Write HTML directory `ferret_html` containing depedency structure. See 
the [dependency HTML output](Dependency-HTML-output) page for an explanation
of the contents of the `ferret_html` directory.

## `--info`

Show info level messages. There are only very few messages at info level.
The most important one informs you about having a header file with the same name _twice_
during `--init` (and only during init).

    info: include 'foo.h' found more than once, for bar.cpp

Ferret tells you, that there is more than one `foo.h` named file in the include search path
of bar.cpp.

## `-v,-vv,-vvv`

Verbosity, more verbosity, incredible verbosity. For testing and bug reporting.

## `--times`

Show various time consumptions. For benchmarking and performance bug reporting.
