Welcome to the ferret wiki!

Ferret is a fast and easy to use build system for C and C++. See the [quick introduction](Ferret-Home).
It's NOT a front end to make or some other tool, ferret _is_ the entire build system and not
only some part of it. 

Jump right in and [get started](Getting-started) with the "Hello world" bazel example
(bazel is a build system by Google). Other wiki pages refer to the bazel example, so it's
best to start by bootstrapping ferret first and then building the example.

One [platform](Platform-config) and multiple [project](Project-config-files) XML files are needed
together with [build properties](Build-properties-configuration) to drive a build. Templates
for these files are shown together with the bazel example.

See the list of [command line options](Command-line-options), but note that only the
`--init`, `-M`, `-p <n>`, `--stop` and `-c` options are important at the beginning.

To some degree, ferret can be extended to work with other files than C/C++ inputs. The
[extension](Extensions) facility can be used to call external tools like moc or rcc from the Qt framework.
Or tools like flex or bison, that generate C/C++ code. Note that in case you have
a very unusual, intricate or special build ferret is likely not the right tool for you.
See [limitations](Limitations).

In essence ferret is a compromise between three aspects: ease of use, build performance
and extensibility, with an emphasis on ease of use and performance. You can't be everything
to all people, you know.

Ferret is fast since it stores _all_ dependencies in a single [dependency graph](Dependency-graph)
which it can transform to [HTML](Dependency-HTML-output).

For an explanation what's inside the tar file created by
[`mkpkg.sh`](https://github.com/mcjurij/ferret/blob/master/mkpkg.sh) see the [package](Package)
description. 

Facebook [Group](https://www.facebook.com/groups/1022315434564848/).