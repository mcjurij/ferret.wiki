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
