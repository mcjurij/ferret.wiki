Let's have a look at the bazel example to find out what ferret thinks the dependencies are.
Assuming [getting started](Getting-started) has been done, just do:

    cd bazel_example
    build/bin/ferret --html

This does not do a build. It reads the project XML, sets up the dependency graph and translates
it to HTML.

Now, start a tiny web server (like thttpd) or use the file: protocol in your browser
to load `bazel_example/ferret_html/index.html`.

The index.html is the root (=start) node of the [projext XML](Project-config-files) structure.
You can navigate by jumping from one project XML node to the next, or by clicking
on the source files to see the build dependencies between source files, libraries and executables.

Click of the link of the index.html. The image below shows the project XML node "main":
![bazel main XML node](images/bazel_main_node.png)

The image below shows the file node for "hello-world.cpp":
![bazel hello-world.cpp node](images/bazel_file_node.png)