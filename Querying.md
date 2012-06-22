# Querying

## Repository information

### Local

The `--list-local` option emits a list of all versions of all packages that are
in the local repository (`[[$FIG_HOME|Environment-variables]]`).

### Remote

The `--list-remote` option produces a list of all versions of all packages that
are in the remote repository (`[[$FIG_REMOTE_URL|Environment-variables]]`).

## Configurations for a package

List all of the [[configs|config]] in a package with `--list-configs`.

The configs specified in `[[package.fig|package definition file]]` in the
current directory:

    fig --list-configs

The configs for a package in the repository:

    fig --list-configs antlr/3.2

## Figuring out package dependencies

Use `[[--list-dependencies|Querying-Dependencies]]`.

## Net effects on the environment

Use `[[--list-variables|Querying-Variables]]`.
