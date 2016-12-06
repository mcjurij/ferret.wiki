# Build properties example

Build properties control where ferret's output goes and what ferret options are set.

Example for a build_$HOSTNAME.properties file:

    OBJDIR=obj/$compile_mode$/$proj_dir$
    BINDIR=bin/$compile_mode$
    LIBDIR=lib/$compile_mode$
    FERRET_P=8
    FERRET_M=DEBUG

Paths may start with a slash.

## OBJDIR

Write all object files (*.o) to this directory tree. $compile_mode$ will
be replaced by mode from either `-M`on the command line or FERRET_M.

$proj_dir$ will be replaced with the directory part coming from the
path where the project.xml resides.

You can also use $compiler_version$ here if you compile with more
than one compiler on the same machine.

## BINDIR

Write all executables to this directory. As above, you can
use $compile_mode$, $proj_dir$ and $compiler_version$ here.

## LIBDIR

write all libraries to this directory. As above, you can
use $compile_mode$, $proj_dir$ and $compiler_version$ here.

In case LIBDIR isn't set, the value from BINDIR is being used.

## ferret options

FERRET_P=8 tells ferret to use 8 processors. Unless overridden
via command line. FERRET_M=DEBUG tells ferret to use DEBUG compile mode.
Can also be overridden via command line. See [list of options](Command-line-options#options-list)
for options that can be set in the build properties and on the command line.

