A minimal platform XML will look like this. The XML header is ignored. Non-ascii characters are not allowed.

    <?xml version="1.0" encoding="ISO-8859-1"?>
    <platform>
        <compiler_version value="GCC"/>
        
        <compiler value="/usr/bin/g++"/>
        <cppflags value=" -Wall " />
        
        <compilerc value="/usr/bin/gcc"/>
        <cflags value=" -Wall " />
        
        <compile_mode value="DEBUG">
            <cppflags value=" -g "/>
            <cflags value=" -g "/>
        </compile_mode>
        
        <compile_trait type="library" >
            <cppflags value=" -fPIC "/>
            <cflags value=" -fPIC "/>
        </compile_trait>
        
        <soext value=".so"/>
        
        <lflags value=" -g -shared "/>
        <eflags value=" -g "/>
    </platform>

* /platform/compiler_version \: can be any string (w/o whitespace), used in build properties to replace $compiler_version$
* /platform/compiler, value attribute \: path to C++ compiler
* /platform/cppflags, value attribute \: flags for C++ compilation
* /platform/compilerc, value attribute \: path to C compiler
* /platform/cflags, value attribute \: flags for C compilation
* /platform/compile_mode, value="DEBUG" attribute \: set options for DEBUG mode
* /platform/compile_mode/cppflags, value attribute \: flags for C++ compilation in DEBUG mode
* /platform/compile_mode/cflags, value attribute \: flags for C compilation in DEBUG mode
* /platform/compile_trait, type="library" attribute \: set options for shared library compilation
* /platform/compile_trait/cppflags, value attribute \: flags for C++ compilation when target type="library"
* /platform/compile_trait/cflags, value attribute \: flags for C compilation when target type="library"
* /platform/soext, value attribute \: extension to be used for shared libraries
* /platform/lflags, value attribute \: linker flags for building shared libraries (type="library")
* /platform/eflags, value attribute \: linker flags for building executables (type="executable")

You can have as many compile modes as you want. The compile mode can be picked
using `-M` on the command line, or by setting FERRET_M in the build properties (see also the 
[build properties](Build-properties-configuration) documentation). If neither are set, the compile mode is set to "DEBUG".

Possible compile trait types are "executable" and "library" (also "staticlib" but it's unusual). See also
the [project XML](Project-config-files) documentation. Compile trait flags for "library"
must always have the `-fPIC` compilation flag set (PIC=position independent code).

By looking at the bazel example, you'll see that the cppflags are concatenated depending
on the compile mode and compile trait, while /platform/cppflags are always present.

# Using external includes and libraries

Let's have a look at the ncurses_example (ncurses is a library
for text user interfaces (TUIs)). Please make sure the ncurses development package is installed
(for deb based that would be `apt-get install ncurses-dev`).
After that copy the ferret package over to the ncurses_example (see [getting started](Getting-started)
on how to create the package) and unpack it.

The include and library paths for the ncurses library are
the standard include and library paths except if you had installed your own version
of the ncurses library in a different location. But for the moment we ignore the
standard paths and pretend we'd have to specify them to be able to use ncurses.

Everything that's external is a tool in the platform XML, like so:

    <tool name="ncurses">
        <cppflags value=" -DDUMMY_EXAMPLE_DEFINE_FOR_CPP "/>
        <cflags value=" -DDUMMY_EXAMPLE_DEFINE_FOR_C "/>
        <incdir value="/usr/include"/>
        <libdir value="/usr/lib64"/>
        <lib value="ncurses"/>
    </tool>

Copy this tool specification over to your `platform_$HOSTNAME.xml`.

Using it is easy, see `ncurses_example/hello/project.xml`:

    <project module="ncurses_example" name="hello" target="hello_ncurses" type="executable">
        <usetool name="ncurses" />
    </project>

Then build by
    
    build/bin/ferret --init --info .
    build/bin/ferret

and examine the output. The output of the compile step is:

    /usr/bin/gcc -c -o obj/DEBUG/hello/hello_ncurses.o hello/src/hello_ncurses.c -Wall -g -DDUMMY_EXAMPLE_DEFINE_FOR_C   -Ihello/src  -I/usr/include

Where `-I/usr/include` comes from usetool.

And the output of the link step is:

    g++ -o bin/DEBUG/hello_ncurses  -g   obj/DEBUG/hello/hello_ncurses.o      -lncurses     -L/usr/lib64

Where `-lncurses` and `-L/usr/lib64` come from usetool.

Within the `tool` tag, the `sync` tag can be used to copy external libraries over from a central server
`<sync use="rsync" source="srv_name..."  target="local_directory" ../>`. This calls the `build/ferret_sync_rsync.sh` script to call rsync, which is a file copy tool that works with checksums to avoid unnecessary copying.


# Defines

Use

    <define name="FOO" value="BAR" />

to set a define. Defines are replaced using `${FOO}` or `$(FOO)` style at almost all places (all places
that make sense). Defines not found are taken from the environment, so `${HOSTNAME}` will give you `$HOSTNAME`
from the shell.
