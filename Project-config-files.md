# Project XML configuration files

Let's take a look at the bazel example to understand project XML files. They establish the
connection between source files, libraries and executables. Thus they also specify what is
called a target. A target can be a (shared) library or an executable. The default start
project XML is `build/project.xml`. Project XML files are read recursively beginning with the
default start or the one set via the `--proj` command line option.

Note: XML headers are ignored and therefore not shown. Non-ascii characters are not allowed.

The bazel example has three project.xml files:

    build/project.xml
    main/project.xml
    lib/project.xml

While this is the directory structure:

    bazel_example/build
    bazel_example/main
    bazel_example/main/src
    bazel_example/lib
    bazel_example/lib/src

Source code to be found in the `bazel_example/main/src` and `bazel_example/lib/src`
directories. Ferret tries to compile everything that has a known extension.

The start build/project.xml contains:

    <project module="bazel_example" name="bazel_example">
       <sub name="main" />
    </project>

There is no target defined. Nothing to compile here (no src sub-dir).
It says it depends on the sub-project "main", located at `<base_dir>/main/project.xml`.
The module and name attributes are mostly informatory.

main/project.xml contains:

    <project module="bazel_example" name="bazel_main" target="main" type="executable">
       <sub name="lib" />
    </project>

It says that all files in `<base_dir>/main/src` have to be compiled to produce the "main" target
which is of type "executable". Further it depends on the sub-project "lib", located at
`<base_dir>/lib/project.xml`.

lib/project.xml contains:

    <project module="bazel_example" name="bazel_lib" target="bazellib" type="library">
    </project>

It says that all files in `<base_dir>/lib/src` have to be compiled to produce the "bazellib" target
which is of type "library", i.e. a shared library. The linker output is libbazellib.so. The lib
prefix is fixed, but the ".so" extension is set in the platform XML (soext).

As the "main" target depends on the "bazellib" target, ferret knows that it has to build
the "bazellib" target first.

Reading all project XML is always the first thing ferret does, combined with reading the contents
of all src directories. The relations (sub-tag) from the project.xml files set out a graph having a node
from every project.xml file and an edge from every sub-tag. Introducing a cycle will be detected and reported
as an error. From this information a single dependency graph to drive the build is constructed in the next stage.

For static libraries you can set the type to "staticlib". But since using static libraries has
become _very_ unusual, I see this as a legacy only feature and certainly do not recommend using
it. The ".a" extension is set in the platform XML (staticext).

# Using external libraries with usetool

External libraries like the ncurses library are specified using `usetool name="..."`, where name is the name
that has been given to the tool in the [platform XML](Platform-config#using-external-includes-and-libraries). The
[ncurses](../blob/master/ncurses_example/hello/project.xml) and [Qt](../blob/master/Qt_example/application/project.xml) examples use `usetool`.

# Using extensions

Extensions have their own tags and are registered during start up. The
[Qt example project XML](../blob/master/Qt_example/application/project.xml) uses two extensions
that come with the Qt framework.
See the [extensions](Extensions) page on how extensions are configured to call external tools.
