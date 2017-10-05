Please execute all of the following in a single terminal/shell.

Download the master branch zip if you have a gcc 6.x/7.x, the last release if your gcc is older.

    unzip ferret-master.zip
    cd ferret-master

Not all shells have HOSTNAME exported.

    export HOSTNAME

Bootstrap ferret and create a tar file.

    ./bootstrap.sh

    ./mkpkg.sh

Now copy the tar file over to the bazel example.

    cp ferret_build.tgz bazel_example/
    cd bazel_example/
    tar zxvf ferret_build.tgz

Note that the bootstrap step created a `platform_$HOSTNAME.xml` file for you
which is part of the package. (the heron64 files are from my machine.)

Initialize ferret.

    build/bin/ferret --info --init .

Just ignore warnings about missing (out of tree) headers.

Build utilizing two processors.
    
    build/bin/ferret -p 2

Execute the bazel example:

    LD_LIBRARY_PATH=bin/DEBUG/  bin/DEBUG/main

This will print "Hello world" and in the next line the current date & time.

Note, that if you'd change a source file (or add/delete a source file), all you had
to do is the `build/bin/ferret -p 2` step to get up-to-date.

The configuration to build this example is found in `bazel_example/build/platform_$HOSTNAME.xml`,
which is the [platform XML configuration](Platform-config), in [three project XML files](Project-config-files)
and in the [build properties](Build-properties-configuration). 

If you'd add a sub directory for an additional library or executable the _only_ additional
configuration file you need to add is a project XML file (and a sub-tag in an existing project.xml referring to it).
If you add a source file to an existing structure you don't have to add or edit any configuration.
There is no need to tell ferret dependencies on a source file basis like with most other build systems.
Ferret eagerly does it for you! No `--init` run needed.

For a little assistance there are q&d scripts for [libraries](../blob/master/new_library.pl) and
[executables](../blob/master/new_executable.pl). These script create `project.xml` files and directories
for you. For `new_library.pl` you need to install the Perl file slurp module (`yum install perl-File-Slurp`
or `aptitude install libfile-slurp-perl`).

