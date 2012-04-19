# Expansions in variables

The values of `[[set|Statement-set]]` statements and the components of [[path
statements|Statements-path]] are subject to expansion of at signs (`@`) and
based upon `[[retrieve|Statement-retrieve]]` statements.  These substitutions
work under the assumption that the variables represent filesystem paths.

## When expansion will occur

Variable expansion only happens in [[named packages|Package-Named-vs-Unnamed]].
Furthermore, since `[[retrieve|Statement-retrieve]]` statements are only
effective if `--update` or `--update-if-missing` are specified on the [[command
line]], you can get different values for variables based upon whether you're
updating or not.  (Theoretically, this should not affect the behavior of
programs that correctly use the effects of [[environment
variables|Statements-environment-variable]].)

## Summary

### At signs

First, all at signs (`@`) are replaced with the base directory of the package,
unless escaped.  E.g., for a [[named package|Package-Named-vs-Unnamed]]
containing

    config default
        set VARIABLE=FOO@BAR
    end

the value of `VARIABLE` will have `@` replaced with a subdirectory of
`[[$FIG_HOME|Environment-variables]]`.  Unsurprisingly, the value of `VARIABLE`
given

    config default
        set VARIABLE=FOO\@BAR
    end

will be "FOO@BAR".

### Retrieves

After at sign substitution, [[retrieves|Statement-retrieve]] are taken account.
Since a `retrieve` will change the path for a given file or directory, the
variable needs to have the new location substituted.

By default, files will copied directly into the target directory, truncating
any sub-paths.  Say that `@/foo/bar/baz/somefile` is the location of a file
within a package and that the following statements are in effect:

    retrieve SOMEPATH->somedirectory
    set SOMEPATH=@/foo/bar/baz/somefile

Then, `somefile` will be copied into `somedirectory` and `SOMEPATH` will be set
to "somedirectory/somefile".  If you need to preserve subdirectory structure,
indicate this in the value by using `//` as a directory delimiter at the level
that you need preserved.  If these statements are in effect:

    retrieve SOMEPATH->somedirectory
    set SOMEPATH=@/foo/bar//baz/somefile

Then, `somefile` will be copied into `somedirectory/baz` and `SOMEPATH` will be
set to "somedirectory/baz/somefile".

## Details

### At signs

### Retrieves

* Directories vs regular files.
* "//" preservation.
