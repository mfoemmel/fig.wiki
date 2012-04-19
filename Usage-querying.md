# Querying

## Repository information

## `--list-local`

Emits a list of all versions of all packages that are in the local repository
(`[[$FIG_HOME|Environment-variables]]`).

## `--list-remote`

Produces a list of all versions of all packages that are in the remote
repository (`[[$FIG_REMOTE_URL|Environment-variables]]`).

## `--list-configs`

Lists all of the [[configs|Statement-config]] in a package

The configs specified in `package.fig` in the current directory:

    fig --list-configs

The configs for a package in the repository:

    fig --list-configs antlr/3.2

## Figuring out package dependencies

`[[--list-dependencies|Querying-Dependencies]]`

## Net effects on the environment

`[[--list-variables|Querying-Variables]]`
