WIP

    FERRET
    10 10 DEBUG
    build/build_batman.properties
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
