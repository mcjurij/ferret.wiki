# Getting list of command line options

Enter an option ferret does not understand to get the list, like `-h`:

    ferret [options] [base_dir]
       --init  <base_dir>      write new file db, <base_dir> must contain build directory, compile mode is DEBUG
       -M <mode> <base_dir>    init with compile mode <mode>
       -p <n>                  use <n> processors, default is 1
       --stop                  stop on first error, default is ignore
       --deep                  follow dependencies of shared libraries
       --prop <properties>     use <properties> file when init, default is build/build_$HOSTNAME.properties
       --proj <project_dir>    use <project_dir> as root node, default is build (using build/project.xml)
       -q                      quick mode, build project of the sub directory only
       -c                      full clean
       --eclean                object/library/executable clean
       --oclean                object only clean
       -d <n>                  recursion depth of <n> during clean, default is maximum
       --ignhdr                write a list of headers to ignore
       --scfs                  support crappy file systems, having imprecise time stamps
       -t <target>             build only <target> (can be comma separated list), default is all
       --make                  write Makefile
       --html                  write HTML directory containing depedency structure
       --info                  show info level messages
       -v,-vv,-vvv             verbosity, more verbosity, incredible verbosity
       --times                 show various time consumptions

# Options list

## `--init  <base_dir>`

## `-M <mode> <base_dir>`

Default: "DEBUG"

Build properties option: FERRET_M, Value: value string from compile_mode tag in platform_$HOSTNAME.xml

## `-p <n>`

Default: 1, maximum 24

Build properties option: FERRET_P, possible value: Number

## `--stop`

Default: N

Build properties option: FERRET_STOP, possible value: Y or N

## `--deep`

Default: N

Build properties option: FERRET_DEEP, possible value: Y or N

## `--prop <properties>`

## `--proj <project_dir>`

## `-q`

## `-c`

## `--eclean`

## `--oclean`

## `-d`

## `--ignhdr`

## `--scfs`

Default: N

Build properties option: FERRET_SCFS, possible value: Y or N

## `-t <target>`

## `--make`

## `--html`

## `--info`

## `-v,-vv,-vvv`

## `--times`
