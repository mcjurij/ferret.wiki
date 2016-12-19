Ferret is a fast build system for C/C++ users. It runs under Linux only.

A project with roughly 2100 C++ compilation units (i.e. *.cpp files) is build in around 4 minutes on a
8 core machine. When the build is up to date, the answer to the question "what do I have to build now?"
is given in about 1 second (when the file system cache is hot) for the same amount of files.

Ferret reads its configuration from very simple [XML](Why-XML%3F) files. One with global options (compiler flags,
external libraries etc.) and one for each directory (project.xml). Every executable or library has
its own sub directory and project.xml. Using the sub-tag in a project.xml
you can refer to another project.xml. Adding a file to the build is simple: You simply put it in
the `src` directory that is alongside the project.xml file and it becomes part of the build. 

One of the main features of ferret is that you can add a source file without editing any configuration.

Ferret is written in C++ and does not use any external library. Some parts are very C'ish for
performance reasons, so be warned.

To get started jump to the wiki [home](https://github.com/mcjurij/ferret/wiki).
