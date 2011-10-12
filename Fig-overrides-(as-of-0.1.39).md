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
