# Base package

All operations involving packages have a base package, the root of the
dependency tree that is being worked on.  (Operations not involving packages
are things like `--list-local` and `--list-remote`.)  The base package comes
from a local file or from a repository.

For a command like

    fig -- echo foo

the base package is the contents of the `package.fig` file in the current
directory, if it exists.  If there is no file by that name, than an empty base
package is created in memory.  (This allows options like `--set` and
`--include` to work.)

Similarly,

    fig --nofile -- echo foo

creates an empty, in-memory base package.

As an alternative to `package.fig`, you can specify the file the base package
comes from:

    fig --file different.fig -- echo foo

Finally, you can specify a package from the repository using a [[package
descriptor]]:

    fig some-package/a-version -- echo foo

In all the examples above, the "default" `[[config|Statement-config]]` will be
applied.  If you wish to use a different `config` (or are forced to because
there is no "default" `config` in the base package), you can specify that via
`--config` for base packages from files:

    fig --file different.fig --config non-default -- echo foo

or include the config in the package descriptor:

    fig some-package/a-version:non-default -- echo foo
