# Command-line Usage

Fig recognizes the following options:

## Flags

    -g, --get VARIABLE               print value of environment variable VARIABLE
        --list-local, --list         list packages in $FIG_HOME
        --list-configs               list configurations
        --list-dependencies          list package dependencies, recursively
        --list-variables             list all variables defined/used by package and its dependencies
        --list-remote                list packages in remote repo
        --list-tree                  for listings, output a tree instead of a list
        --list-all-configs           for listings, follow all configurations of the base package
        --clean                      remove package from $FIG_HOME
        --publish                    install package in $FIG_HOME and in remote repo
        --publish-local              install package only in $FIG_HOME
    -c, --config CONFIG              apply configuration CONFIG, default is "default"
        --file FILE                  read Fig file FILE. Use '-' for stdin. See also --no-file
        --no-file                    ignore package.fig file in current directory
    -p, --append VARIABLE=VALUE      append (actually, prepend) VALUE to PATH-like environment variable VARIABLE
    -i, --include DESCRIPTOR         include package/version:config specified in DESCRIPTOR in environment
    -s, --set VARIABLE=VALUE         set environment variable VARIABLE to VALUE
        --archive PATH               include PATH archive in package (when using --publish)
        --resource PATH              include PATH resource in package (when using --publish)
    -u, --update                     check remote repo for updates and download to $FIG_HOME as necessary
    -m, --update-if-missing          check remote repo for updates only if package missing from $FIG_HOME
    -l, --login                      login to remote repo as a non-anonymous user
        --force                      force-overwrite existing version of a package to the remote repo
        --figrc PATH                 add PATH to configuration used for Fig
        --no-figrc                   ignore ~/.figrc
        --log-config PATH            use PATH file as configuration for Log4r
        --log-level LEVEL            set logging level to LEVEL
                                       (off, fatal, error, warn, info, debug, all)
        --suppress-warning-include-statement-missing-version
                                     don't complain about "include package" without a version
    -?, -h, --help                   display this help text
    -v, --version                    print Fig version
        --                           end of Fig options; anything after this is used as a command to run
        --command-extra-args         end of Fig options; anything after this is appended to the end of a
                                     "command" statement in a "config" block.

Some of these options may also be expressed as statements in a package.fig
file.  For instance, `--append`, `--archive`, `--resource`, `include`.

## Environment Variables Influencing Fig's Behavior

    FIG_REMOTE_URL      Required for operations involving the remote repository.
    FIG_HOME            Optional - Location of local repo cache. Defaults to $HOME/.fighome.

    FIG_REMOTE_LOGIN    Required for --login, unless $HOME/.netrc is configured.
    FIG_REMOTE_USER     Required for --login, unless $HOME/.netrc is configured.
    FIG_FTP_THREADS     Optional - Size of FTP session pool. Defaults to 16.

## Commands affected by environment variables

### `--list-remote`

When using the `--list-remote` command against an FTP server, Fig uses a pool
of FTP sessions to improve performance. By default it opens 16 connections, but
that number can be overridden by setting the `FIG_FTP_THREADS` environment
variable.

### `--login`

If the `--login` option is supplied, Fig will look for credentials.  If
environment variables `FIG_REMOTE_USER` and/or `FIG_REMOTE_PASSWORD` are
defined, Fig will use them instead of prompting the user.  If ~/.netrc exists,
with an entry corresponding to the host parsed from `FIG_REMOTE_URL`, that
entry will take precedence over `FIG_REMOTE_USER` and `FIG_REMOTE_PASSWORD`.
If sufficient credentials are still not found, Fig will prompt for whatever is
still missing, and use the accumulated credentials to authenticate against the
remote server.  Even if both environment variables are defined, Fig will only
use them if `--login` is given.
