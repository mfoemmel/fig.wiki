(The following comments apply to Fig 0.1.39 and above.)

Sometimes dependencies don't get along.  Suppose two dependencies, A and B, depend on different versions of the same package, C.

    config default
       include A/1.0.0
       include B/1.0.0
    end

If dependency A relies on C/2.0.1, but dependency B wants C/2.0.0, a "fig -u" will produce a complaint something like this:

    Version mismatch: C
    B/1.0.0:default
      C/2.0.1:default
    A/1.0.0:default
      C/2.0.0:default

What to do?  As a peace-making parent, your fig file can resolve the squabble by telling B, "Hey, it's OK, the older C will work for you."

    config default
       include A/1.0.0
       include B/1.0.0:default override C/2.0.0
    end

And if that still doesn't do it, then you can always take away B's iPod.

## Multiple overrides
Demonstrates the syntax for how a package may override multiple dependencies
(assuming the dependencies are resolved in a "default" config section).  For
the example below, assume the following packages are published:  foo/1.2.3, foo/1.2.4,
foo/1.2.5, blah/2.0.0, and blah/2.0.1.

`baz` normally includes foo/1.2.4 and blah/2.0.1, but the top-level config
overrides these dependencies.  Additionally, it overrides foo/1.2.4 in the
`cat` package.

### Top-level config

    config default	
        include bar/4.5.6
        include baz/7.8.9:default override foo/1.2.3 override blah/2.0.0
        include cat/10.11.12 override foo/1.2.3
    end

### bar/4.5.6

    config default
        include :nondefault
    end

    config nondefault
        include foo/1.2.3
        include blah/2.0.0
    end

### baz/7.8.9

    # Multiple overrides will work for "default", even if 
    # indirectly specified.
    config default
        include :nondefault
    end
    config nondefault
        include foo/1.2.4
        include blah/2.0.1
    end

### cat/10.11.12

    config default
        include foo/1.2.5
    end

## Transitive Overrides

An override applies to all transitive dependencies as well, beginning from the include at which the override is specified.  (The override does not apply to other includes in the config).  For example, suppose you include these two packages...

foo/1.2.3, which includes sub/2.0.0, which includes junit/1.2.1

bar/4.5.6, which includes sub/2.0.0, which includes junit/1.2.1

...and you need to override the version of junit in foo:

    config default
        include foo/1.2.3 override junit/7.8.9
        include bar/4.5.6 # ERROR
    end

This config would produce a version mismatch error; "bar" would still be including the old version of junit, because the override applies transitively to foo's inclusions, but not to bar's inclusions.  To fix the error, you would need to override junit separately for bar's include tree.

    config default
        include foo/1.2.3 override junit/7.8.9
        include bar/4.5.6 override junit/7.8.9
    end

If overrides were not transitive, you'd have to do something like this (note that the "with" syntax isn't part of Fig functionality, at least as of 0.1.39):

    config default
        include sub/2.0.0 override junit/1.2.1 with 7.8.9
        include foo/1.2.3 
        include bar/4.5.6
    end

The override would have to affect all of the includes within the same config, otherwise there would be no way to include "foo" without getting a conflict. This would override the version of junit in "bar" as well, which may not be what we want.
