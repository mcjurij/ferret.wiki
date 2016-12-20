# XML Parser

The XML parser knows ASCII only. XML headers are ignored. Supporting a bazillion number
of encodings like full XML parsers do would impact performance and not have much, if any,
practical advantage.

# Include Scanner

The `ferret_inc` include scanner looks out for `#include..` directives only. It does
not evaluate prepocessor ifs, defines and so on. That means for one that includes will
be found that are not in use (not a problem) and for another that using
a define instead of a file name on a `#include..` line does not work.

If you rely on this questionable feature you can change `ferret_dep.sh` to call
g++/gcc instead of `ferret_inc`. This hasn't been tested for a while, though.
Ferret calls `ferret_dep.sh` for all .cpp, .c _and_ .h files and not only for .cpp, .c files.

If you call g++/gcc giving it a .h file it still assumes you want to have a make style rule
as a result :-/. Not nice, but not a problem as we are not interested on the target (the file
name before the : in the *.d files), but in the include dependencies found.


# Project XML Structure

You must follow the strict rules for organizing your source: Only _one_ library
or _one_ executable per project.xml. Files outside of `src` are ignored. Sub directories
in `src` are ignored (I'm thinking of making this optional).

You can have project.xml files that only refer to other project.xml files without
a `src` directory. You can NOT have a project.xml that has target type "library" or 
"executable" and only have .h files in `src`.

# Extensions

For builds that call tools or do other stuff, that do not follow the "take file then
produce output" pattern, it will most likely be impossible to use ferret. It all depends
on the question: "Can the dependency graph structure created by an extension be expressed?".

If it can't be in the XML it might be possible to do it in the C++ code (like with 
the flex extension. It wouldn't be needed for flex, it just was there before the XML extension
mechanism existed). Admittedly that is not easy.

# Out of Tree Headers

Ferret does not care about any header source file outside of the your source tree (aka "the tree"),
like iostream, vector or cstdlib. If an external library gets updated
(`tool` tag in the plaform_$HOSTNAME.xml) you have to do a full clean and build.

Ignoring includes that are out of the tree is a conscious decision. My opinion here is
that the effort of checking time stamps of headers that almost never change is not
worth it.
