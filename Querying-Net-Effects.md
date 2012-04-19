# Querying Fig Net Effects

If you've got a long chain of dependencies of packages, it can be challenging
to figure out the full effects of it or where a particular setting came from.
There are a number of commands for just figuring out what's going on.

## `--get VARIABLE`

Emits the net value of a single variable, e.g.

    fig --get LD_LIBRARY_PATH

## `--list-dependencies`

This will give you the total set of packages you're pulling in.

For example, if you have package A which depends upon packages B and C
which both depend upon package D, running

    fig --list-dependencies A/1.2.3

will give you

    B/2.3.4
    C/3.4.5
    D/4.5.6

If there are no dependencies and stdout is connected to a terminal you'll get:

    fig --list-dependencies package-with-no-dependencies/1.2.3

    <no dependencies>

However, if stdout is not connected to a terminal:

    fig --list-dependencies package-with-no-dependencies/1.2.3 | cat

    [no output]

## `--list-variables`

This gives you the environment variables and their values that Fig
adds/overrides from the environment variables inherited by the invoking program
(e.g. shell, `cron`, etc.).

Say you've got package A that looks like

    config default
        set FOO=from_a
        set BAR=from_a

        include B/1.2.3
    end

and package B that looks like

    config default
        set BAR=from_b
    end

then running

    fig --list-variables A/1.2.3

will give you

    BAR=from_b
    FOO=from_a

Note that the output of `--list-variables` _only_ includes variables that Fig
actually changes.  If you want to see the net environment produced by Fig,
including variables inherited by Fig itself, do something like this:

    fig ... -- printenv | sort

## Delving deeper

The following apply to both `--list-dependencies` and `--list-variables`.

### `--list-all-configs`, a.k.a. "What's everything I can possibly get?"

Unlike the default behavior which will only look at a single base
configuration, this option will cause Fig to follow all of the dependencies
using all the configurations in the [[base package|Package-Base]].  This will
not follow all configurations in all depended upon packages, only the ones
reachable by one of the configurations in the [[base package|Package-Base]].

For a simple [[base package|Package-Base]] like

    config default
        set FOO=bing
        set BAR=bang

        include blah/1.2.3
    end

    config nondefault
        set BAR=bong
        set BAZ=beng
    end

and package "blah" like

    config default
        FROM_B_DEFAULT=x
    end

    config nondefault
        FROM_B_NONDEFAULT=x
    end

running

    fig --list-variables --list-all-configs

will give you

    BAR
    BAZ
    FOO
    FROM_B_DEFAULT

i.e. all of the variables that can be set via any dependency path starting with
a configuration in the base package.  You only get variable names and not
values because walking a single path through all dependencies cannot be done.

Similarly, using `fig --list-dependencies --list-all-configs` with a [[base
package|Package-Base]] containing

    config default
        include foo/1.2.3
    end

    config nondefault
        include foo/4.5.6
    end

will emit

    foo/1.2.3
    foo/4.5.6

### `--list-tree`, a.k.a. "Hey, where'd that come from?"

Following the example from `--list-dependencies` above, if you additionally
specify `--list-tree`, you'll get a nested dependency tree:

    fig --list-dependencies --list-tree A/1.2.3

    A/1.2.3
        B/2.3.4
            D/4.5.6
        C/3.4.5
            D/4.5.6

If you don't specify a package descriptor, but you've got a `package.fig`
file in the current directory with the same dependencies as package A
above, you'll get

    fig --list-dependencies --list-tree

    <unpublished>
        B/2.3.4
            D/4.5.6
        C/3.4.5
            D/4.5.6

For `--list-variables`, if you have package A

    config default
        set A1=blah
        set A2=blah

        include C/1.2.3
        include B/1.2.3
    end

package B

    config default
        set B1=blah
        set B2=blah
    end

and package C

    config default
        set C1=blah
        set C2=blah
    end

and you run `fig --list-variables --list-tree A/1.2.3`, you'll get

    A/1.2.3
    |   A1 = blah
    |   A2 = blah
    '---C/1.2.3
    |       C1 = blah
    |       C2 = blah
    '---B/1.2.3
            B1 = blah
            B2 = blah

You can tell the difference between a `set` statement and a
`add`/`append`/`path` statement by the output indicating the behavior of the
latter kind of statement.  E.g. for a `package.fig` containing

    config default
        set    FOO=bing
        append BAR=bong
    end

running `fig --list-variables --list-tree` will get you

    <unpublished>
        BAR = bong:$BAR
        FOO = bing

as a `add`, `append`, or `path` statement will prepend the value to the
existing value of the variable.
