# `include`

Can be used in two ways: to affect configurations and to declare package
dependencies.

## Syntax

    config something
        include package-descriptor [override package/version [...]]
    end

Where `package-descriptor` is a [[package-descriptor]] and overrides'
`package/version` are also [[package descriptors|package descriptor]], but the
config portion is not allowed.

Can also be specified on the [[command-line]] via the `--include` option.

## Pull one configuration into another

You can get the effects of one configuration in another by using the name of
the other configuration preceded by a colon:

    config a
        include :b
    end

    config b
        ...
    end

## Declare a package dependency

States that one package should be installed prior to the current one; can
specify a configuration in the other package.

    config default
        include somepackage/1.2.3:some_non_default_configuration
    end

Dependency version conflicts can be resolved by [[using `override`
clauses|Overrides]].

Say you've got a "base-dependency" package.  Then, in the `package.fig` for
"middle-dependency-a" you have

    config default
        include base-dependency/1.2.3
    end

And in the `package.fig` for "middle-dependency-b" you have

    config default
        include base-dependency/3.2.1
    end

Finally, in the `package.fig` for the package you're working on you've got

    config default
        include middle-dependency-a
        include middle-dependency-b
    end

This will produce a conflicting requirement on "base-dependency".  Resolve this
by either matching the version of one dependency to another:

    config default
        include middle-dependency-a override base-dependency/3.2.1
        include middle-dependency-b
    end

Or specify the same version to both:

    config default
        include middle-dependency-a override base-dependency/2.2.2
        include middle-dependency-b override base-dependency/2.2.2
    end

Multiple `override` clauses can be specified in a single `include` statement.
