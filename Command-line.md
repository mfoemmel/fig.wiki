# Command-line Usage

    fig [...] [DESCRIPTOR] [--update | --update-if-missing] [-- COMMAND]
    fig [...] [DESCRIPTOR] [--update | --update-if-missing] [--command-extra-args VALUES]

    fig {--publish | --publish-local} DESCRIPTOR
        [--resource PATH]
        [--archive  PATH]
        [--override  DESCRIPTOR]
        [--include  DESCRIPTOR]
        [--force]
        [...]

    fig --clean DESCRIPTOR [...]

    fig --get VARIABLE                                         [DESCRIPTOR] [...]
    fig --list-configs                                         [DESCRIPTOR] [...]
    fig --list-dependencies [--list-tree] [--list-all-configs] [DESCRIPTOR] [...]
    fig --list-variables [--list-tree] [--list-all-configs]    [DESCRIPTOR] [...]
    fig {--list-local | --list-remote}                                      [...]

    fig {--version | --help}

A `DESCRIPTOR` is a [[package descriptor|Package-Descriptor]].

Almost all operations involve a [[base package|Package-Base]].  Where the
[[base package|Package-Base]] comes from is determined by whether a
[[descriptor|Package-Descriptor]] is specified and whether a publish action is
invoked.

# Options by type

## Fig information

    -?, -h, --help                   display this help text
    -v, --version                    print Fig version

## [[Repository information|Usage-querying]]

        --list-local, --list         list packages in $FIG_HOME
        --list-remote                list packages in remote repo

## [[Package information|Usage-querying]]

        --list-configs               list configurations
        --list-dependencies          list package dependencies, recursively
        --list-variables             list all variables defined/used by package and its dependencies
        --list-tree                  for listings, output a tree instead of a list
        --list-all-configs           for listings, follow all configurations of the base package
    -g, --get VARIABLE               print value of environment variable VARIABLE

## [[Package/configuration specification|Usage-package-definition]]

    -c, --config CONFIG              apply configuration CONFIG, default is "default"
        --file FILE                  read Fig file FILE. Use '-' for stdin. See also --no-file
        --no-file                    ignore package.fig file in current directory

The following are equivalent to the statements by the same name in a
package.fig file: `[[append|Statement-append]]`,
`[[override|Statement-override]]`, `[[include|Statement-include]]`,
`[[set|Statement-set]]`, `[[archive|Statement-archive]]`, and
`[[resource|Statement-append]]`

    -p, --append VARIABLE=VALUE      append (actually, prepend) VALUE to PATH-like environment variable VARIABLE
    -i, --include DESCRIPTOR         include package/version:config specified in DESCRIPTOR in environment
        --override DESCRIPTOR        dictate version of package as specified in DESCRIPTOR
    -s, --set VARIABLE=VALUE         set environment variable VARIABLE to VALUE
        --archive PATH               include PATH archive in package (when using --publish)
        --resource PATH              include PATH resource in package (when using --publish)

## [[Publishing|Usage-publishing]]

        --publish                    install package in $FIG_HOME and in remote repo
        --publish-local              install package only in $FIG_HOME
        --force                      force-overwrite existing version of a package to the remote repo

## [[Running commands|Usage-runtime]]

        --                           end of Fig options; anything after this is used as a command to run
        --command-extra-args         end of Fig options; anything after this is appended to the end of a
                                     "command" statement in a "config" block.

If you aren't publishing, then these will be applied prior to loading the
[[base package|Package-Base]].

## [[Repository maintenance|Usage-installing-updating]]

    -u, --update                     check remote repo for updates and download to $FIG_HOME as necessary
    -m, --update-if-missing          check remote repo for updates only if package missing from $FIG_HOME
    -l, --login                      login to remote repo as a non-anonymous user
        --clean                      remove package from $FIG_HOME

## Output

        --log-config PATH            use PATH file as configuration for Log4r
        --log-level LEVEL            set logging level to LEVEL
                                       (off, fatal, error, warn, info, debug, all)
        --suppress-warning-include-statement-missing-version
                                     don't complain about "include package" without a version

## [[Fig Configuration|Configuration]]

        --figrc PATH                 add PATH to configuration used for Fig
        --no-figrc                   ignore ~/.figrc

# Options affected by [[environment variables|Environment variables]]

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
