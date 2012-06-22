# Named versus Unnamed Packages

A named package is any one that has been loaded via a [[package descriptor]].
Otherwise, it is unnamed.

The only package that may be loaded by anything other than a [[package
descriptor|Package-Descriptor]] is the [[base package|base package]].

The implication of this is that a named package will have been published.

The primary effect of the difference is whether and how various [[expansions]]
occur.
