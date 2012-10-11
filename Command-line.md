# Command-line Usage

    fig [...] [DESCRIPTOR] [-- COMMAND]
    fig [...] [DESCRIPTOR] --command-extra-args VALUES
    fig [...] [DESCRIPTOR] --run-command-statement

    fig {--publish | --publish-local} DESCRIPTOR
        [--resource       PATH]
        [--archive        PATH]
        [{-i | --include} DESCRIPTOR]
        [--override       DESCRIPTOR]
        [--force]
        [...]

    fig {-g | --get} VARIABLE                                  [DESCRIPTOR] [...]
    fig --list-dependencies [--list-tree] [--list-all-configs] [DESCRIPTOR] [...]
    fig --list-variables    [--list-tree] [--list-all-configs] [DESCRIPTOR] [...]
    fig --list-configs                                         [DESCRIPTOR] [...]
    fig --dump-package-definition-text                         [DESCRIPTOR] [...]
    fig --dump-package-definition-parsed                       [DESCRIPTOR] [...]
    fig --dump-package-definition-for-command-line             [DESCRIPTOR] [...]
    fig {--list-local | --list-remote}                                      [...]

    fig --clean DESCRIPTOR [...]

    fig --help
    fig --help-long
    fig --options
    fig {-v | --version | --version-plain}

Standard options (represented as "`[...]`" above):

        [-u | --update | -m | --update-if-missing]
        --update-lock-response {wait | fail | ignore}

        [{-s | --set}    VARIABLE=VALUE]
        [{-p | --append} VARIABLE=VALUE]

        [--file PATH] [--no-file]
        [{-c | --config} CONFIG]

        [-l | --login]

        [--log-level LEVEL] [--log-config PATH]
        [--figrc PATH]      [--no-figrc]

        [--suppress-warning-include-statement-missing-version]

A `DESCRIPTOR` is a [[package descriptor]].

Almost all operations involve a [[base package]].  Where the [[base package]]
comes from is determined by whether a [[descriptor|package descriptor]] is
specified and whether a [[publish action|publishing]] is invoked.

Pay attention to [[quoting and escaping|command-line quoting]]; values on the
command-line are interpreted close to the way that the [[v1 grammar]] does.

# Options by type

## Fig information

    -?, -h, --help                   display short usage summary
        --help-long                  display full usage
        --options                    just list Fig options
    -v, --version                    print Fig version
        --version-plain              print Fig version without embellishment (no newline)

## [[Repository information|querying]]

        --list-local, --list         list packages in $FIG_HOME
        --list-remote                list packages in remote repo

## [[Package information|querying]]

    -g, --get VARIABLE               print value of environment variable VARIABLE
        --list-configs               list configurations
        --list-dependencies          list package dependencies, recursively
        --list-variables             list all variables defined/used by package and its dependencies
        --list-tree                  for listings, output a tree instead of a list
        --list-all-configs           for listings, follow all configurations of the base package
        --dump-package-definition-text
                                     emit the unparsed definition of the base package, if there is one
        --dump-package-definition-parsed
                                     emit the parsed definition of the base package
        --dump-package-definition-for-command-line
                                     emit the synthetic package for the other options (--set/--archive/etc.)

## [[Package/configuration specification|package definition]]

    -c, --config CONFIG              apply configuration CONFIG, default is "default"
        --file FILE                  read package definition FILE. Use '-' for stdin. See also --no-file
        --no-file                    ignore package.fig file in current directory

The following are equivalent to the statements by the same name in a [[package
definition file]]: `[[append]]`, `[[set]]`, `[[include]]`, `[[override]]`,
`[[archive]]`, and `[[resource]]`.  See also [[package definition]].

    -p, --append VARIABLE=VALUE      append (actually, prepend) VALUE to PATH-like environment variable VARIABLE
    -s, --set VARIABLE=VALUE         set environment variable VARIABLE to VALUE
    -i, --include DESCRIPTOR         include package/version:config specified in DESCRIPTOR in environment
        --override DESCRIPTOR        dictate version of package as specified in DESCRIPTOR
        --archive PATH               include PATH archive in package (when using --publish)
        --resource PATH              include PATH resource in package (when using --publish)

Note that the order of these options statements is significant in the same way
that they would be in if their statement equivalents were to go into a
`[[config]]` block in a [[package definition file]].  Thus, running

    fig --set FOO=BAR --include package/version:config ...

is significantly different than running

    fig --include package/version:config --set FOO=BAR ...

Also, pay attention to [[quoting and escaping rules|command-line quoting]].

## [[Publishing|publishing]]

        --publish                    install package in $FIG_HOME and in remote repo
        --publish-local              install package only in $FIG_HOME
        --force                      force-overwrite existing version of a package to the remote repo

## [[Running commands|runtime use]]

        --run-command-statement      run the command in even in package definition file (i.e. no descriptor)
        --                           end of Fig options; anything after this is used as a command to run
        --command-extra-args         end of Fig options; anything after this is appended to the end of a
                                     "command" statement in a "config" block.

Note that the values after `--` and `--command-extra-args` are subject to
[[quoting and escaping|command-line quoting]].

*Warning*: if the [[package definition]] uses the [[v1 grammar]], then the use
of `--command-extra-args` will force the [[command]] statement to not use the
shell, even if the [[command]] statement has only one component.

## [[Repository maintenance|installing and updating]]

    -u, --update                     check remote repo for updates and download to $FIG_HOME as necessary
    -m, --update-if-missing          check remote repo for updates only if package missing from $FIG_HOME
    -l, --login                      login to remote repo as a non-anonymous user
        --clean                      remove package from $FIG_HOME
        --update-lock-response TYPE  what to do when update lock already exists
                                       (wait, fail, ignore, default is wait)

If you aren't publishing, then these will be applied prior to loading the
[[base package]].

## Output

        --log-config PATH            use PATH file as configuration for Log4r
        --log-level LEVEL            set logging level to LEVEL
                                       (off, fatal, error, warn, info, debug, all)
        --suppress-warning-include-statement-missing-version
                                     don't complain about "include package" without a version

## [[Fig Configuration|Configuration]]

        --figrc PATH                 add PATH to configuration used for Fig
        --no-figrc                   ignore ~/.figrc

# Options affected by [[environment variables]]

## `--list-remote`

When using the `--list-remote` command against an FTP server, Fig uses a pool
of FTP sessions to improve performance. By default it opens 16 connections, but
that number can be overridden by setting the `FIG_FTP_THREADS` environment
variable.

## `--login`

If the `--login` option is supplied, Fig will look for credentials.  If
environment variables `FIG_REMOTE_USER` and/or `FIG_REMOTE_PASSWORD` are
defined, Fig will use them instead of prompting the user.  If ~/.netrc exists,
with an entry corresponding to the host parsed from `FIG_REMOTE_URL`, that
entry will take precedence over `FIG_REMOTE_USER` and `FIG_REMOTE_PASSWORD`.
If sufficient credentials are still not found, Fig will prompt for whatever is
still missing, and use the accumulated credentials to authenticate against the
remote server.  Even if both environment variables are defined, Fig will only
use them if `--login` is given.
