# Delving deeper

If you've got a long chain of dependencies of packages, it can be challenging
to figure out where a particular setting came from.  You can get more detail
from both <code>[--list-dependencies](Querying-Dependencies)</code> and
<code>[--list-variables](Querying-Variables)</code> by adding these options.

# `--list-all-configs`, a.k.a. "What's everything I can possibly get?"

Unlike the default behavior which will only look at a single base
configuration, this option will cause Fig to follow all of the dependencies
using all the configurations in the [base package](base package).  This will
not follow all configurations in all depended upon packages, only the ones
reachable by one of the configurations in the [base package](base package).

For a simple [base package](base package) like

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

Similarly, using `fig --list-dependencies --list-all-configs` with a [base
package](base package) containing

    config default
        include foo/1.2.3
    end

    config nondefault
        include foo/4.5.6
    end

will emit

    foo/1.2.3
    foo/4.5.6

# `--list-tree`, a.k.a. "Hey, where'd that come from?"

Following the example from `--list-dependencies` above, if you additionally
specify `--list-tree`, you'll get a nested dependency tree:

    fig --list-dependencies --list-tree A/1.2.3

    A/1.2.3
        B/2.3.4
            D/4.5.6
        C/3.4.5
            D/4.5.6

If you don't specify a package descriptor, but you've got a `package.fig` or
`application.fig` file in the current directory with the same dependencies as
package A above, you'll get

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
latter kind of statement.  E.g. for a `application.fig` containing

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

# `--graphviz`, a.k.a. "ASCII art is boring, give me something prettier."

Instead of `--list-tree` you can use `--graphviz` to get
[DOT](http://graphviz.org/content/dot-language) emitted.  Save the output to a
file or redirect to a program that understands
[Graphviz](http://graphviz.org/).  Among the standard programs, `dot` is most
likely the most useful to you.

    fig ... --graphviz | dot -Tx11
