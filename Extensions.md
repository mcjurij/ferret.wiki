Let's take a look at the Qt example to see how extensions work. For this you must have Qt installed.
We'll be using ferret to build the "application" example that comes with Qt (with Qt 5.7 you'll find 
it under `Examples/Qt-5.7/widgets/mainwindows/application`.

As you probably know Qt uses (at least) two tools that generate code. One is the meta object compiler
(moc) and the other one is the resource compile (rcc). For these two we need extensions so that ferret
knows how to call them.  

Navigate to the Examples/Qt-5.7/widgets/mainwindows/application (depending on your Qt version)
and copy the *.qrc, *.h and *.cpp files of this folder over to `Qt_example/application/src`. Copy
the entire `images` folder to `Qt_example/application/src`, as well. Copy ferret_build.tgz to `Qt_example`
untar it, and remove it. Now overwrite `Qt_example/build/platform_$HOSTNAME.xml` with my version
`Qt_example/build/platform_heron64.xml`.

Your tree should look like this:

    Qt_example/
    Qt_example/build
    Qt_example/build/bin
    Qt_example/build/bin/ferret
    Qt_example/build/bin/ferret_inc
    Qt_example/build/platform_heron64.xml
    Qt_example/build/platform_$HOSTNAME.xml
    Qt_example/build/build_heron64.properties
    Qt_example/build/ferret_dep.sh
    Qt_example/build/script_templ
    Qt_example/build/script_templ/...
    Qt_example/build/script_templ/ferret_qtrcc.sh.templ
    Qt_example/build/script_templ/...
    Qt_example/build/script_templ/ferret_qtmoc.sh.templ
    Qt_example/build/script_templ/...
    Qt_example/build/project.xml
    Qt_example/application
    Qt_example/application/project.xml
    Qt_example/application/src
    Qt_example/application/src/mainwindow.h
    Qt_example/application/src/application.qrc
    Qt_example/application/src/mainwindow.cpp
    Qt_example/application/src/images
    Qt_example/application/src/images/open.png
    Qt_example/application/src/images/cut.png
    Qt_example/application/src/images/paste.png
    Qt_example/application/src/images/save.png
    Qt_example/application/src/images/copy.png
    Qt_example/application/src/images/new.png
    Qt_example/application/src/main.cpp

Open your platform_$HOSTNAME.xml and add `-std=gnu++11` to the cppflags, and change
-fPIE to -fPIC in the QT_CPPFLAGS (wasn't needed for Qt 5.3, other versions I don't know).

Initialize:

    cd Qt_example
    build/bin/ferret --info --init .

Build:

    build/bin/ferret

During the build, you see moc and rcc being called.

Run:

    bin/DEBUG/application

Now we'll have a look at the [platform XML](../blob/master/Qt_example/build/platform_heron64.xml), that is without your changes to it. Please open it in another browser window.

Line 3 - 6: defines that can be used in various places.   
Line 41 - 53: a tool for Qt. Similar to what we have seen with the [ncurses example](Platform-config#using-external-includes-and-libraries).   
Line 



