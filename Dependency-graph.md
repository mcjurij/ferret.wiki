# Files and Dependencies

Let's have a look at the bazel example to understand dependencies. Ferret stores files and dependencies
in `<base_dir>/ferret_db/build/ferret_files` (the `build` part depends on the root project XML,
see the `--proj` command line option).

    FERRET
    10 10 DEBUG
    build/build_XXXXX.properties
    --------------
    1 bazel_example*bazel_lib D lib/src/hello-greet.cpp
    2 bazel_example*bazel_lib D lib/src/hello-greet.h
    3 bazel_example*bazel_main D main/src/hello-time.cpp
    4 bazel_example*bazel_main D main/src/hello-time.h
    5 bazel_example*bazel_main D main/src/hello-world.cpp
    6 bazel_example*bazel_lib L bin/DEBUG/libbazellib.so
    7 bazel_example*bazel_lib Cpp obj/DEBUG/lib/hello-greet.o
    8 bazel_example*bazel_main X bin/DEBUG/main
    9 bazel_example*bazel_main Cpp obj/DEBUG/main/hello-time.o
    10 bazel_example*bazel_main Cpp obj/DEBUG/main/hello-world.o
    --------------
    1->2
    3->4
    5->2
    5->4
    6->7
    7->1
    8->6
    8->9
    8->10
    9->3
    10->5

The file has 3 parts separated by dashed lines with:  
1. header  
2. nodes  
3. edges  

Parts 2 and 3 are the graph representation, also viewable [as HTML](Dependency-HTML-output). A node like

    1 bazel_example*bazel_lib D lib/src/hello-greet.cpp

has node id = 1, module="bazel_example" from project XML, name="bazel_lib" from project XML, D is the file type
(also called command,since if it is not D it tells the build engine what to do) and
the file name relative to `<base_dir>`.

An edge like

    1->2

means that 1 depends on 2, that is `lib/src/hello-greet.cpp` (id = 1) depends on `lib/src/hello-greet.h`(id = 2).
This is a regular dependency or simply dependency. If 2 is newer than 1, all nodes dominated by 1 become a target.
1 dominates 7, 6 and 8. 6 and 8 via transitive closure.

Build in (hard coded) file types are:    
`D` for all user files (i.e. the files you check in), D stands for data  
`Cpp` for calling the C++ compiler  
`C` for calling the C compiler  
`L` for calling the linker to produce a shared library  
`X` for calling the linker to produce an executable  
`W` for a weak node (see below)  
`A` for ar (don't!)  
others => come from extensions, see the [Qt example](Extensions), where you'll find `qtmoc` and `qtrcc` in the ferret_files.

As a convention, for the script templates the scheme `ferret_<extension type>.sh.templ` is used. It
is possible that different extensions use the same script template, though I would not recommend that.

Currently the flex (`flex`) and bison (`yac`) extensions are hard coded but this
may change in the future.

# Dependency Types

## Regular Dependencies

Denoted `->`.

The ones mentioned above. They are created e.g. when a file includes another, or a
link step needs an object. >99% of the dependencies are regular dependencies.

## Weak Dependencies

Denoted `-<`.

If an extension produces more than one, i.e. main, output file then weak dependencies go from the main output node to
the secondary output nodes, which must be weak nodes and can therefore only be connected through weak dependencies. That is, if the extension is properly configured. During the build, the engine checks whether a weak node has been created (or has been updated) after the call of the extension command.

![extension with weak nodes](images/ext_graph.png)

The [Qt example](Extensions) uses the qtmoc and qtrcc extensions, but they do not
produce more than one output file. The file names after qtmoc and qtrcc in the ferret_files file
are the only ones created and thus the main output files.

## Anti-dependencies

Denoted `-X`.

The are used to remember a cycle in the dependency graph detected in a previous run.
They are _only_ created by circular includes, so they are very rare.
