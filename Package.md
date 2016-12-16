The ferret package contains these files, $HOSTNAME replaced with real host name:

    build/bin/ferret
    build/bin/ferret_inc
    build/platform_$HOSTNAME.xml
    build/build_$HOSTNAME.properties
    build/ferret_dep.sh
    build/script_templ/ferret_cpp.sh.templ
    build/script_templ/ferret_c.sh.templ
    build/script_templ/ferret_l.sh.templ
    build/script_templ/ferret_x.sh.templ
    build/script_templ/...

### build/bin/ferret

The engine.

### build/bin/ferret_inc

Dependency (*.d) file generator. Reads C/C++ files and recognizes `#include` directives. Called via `ferret_dep.sh` script. See also [limits](Limitations#include-scanner) of ferret_inc.

### build/platform_$HOSTNAME.xml

[Platform XML](Platform-config). Meant as a template.

### build/build_$HOSTNAME.properties

[Build properties](Build-properties-configuration). Meant as a template.

### build/ferret_dep.sh

Called by ferret to call ferret_inc.

### build/script_templ/*.templ

Various script templates. Used to call the compiler, linker and so on.
The scripts generated from these templates are written to
`build/temp/ferret/$HOSTNAME/scripts/` during build. 
