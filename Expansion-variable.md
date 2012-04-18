# Expansions in variables

The values of `[[set|Statement-set]]` statements and the components of [[path
statements|Statements-path]] are subject to expansion of at signs (`@`) and
based upon `[[retrieve|Statement-retrieve]]` statements.

## When expansion will occur

Variable expansion never happens in [[unnamed
packages|Package-Named-vs-Unnamed]].  Furthermore, since
`[[retrieve|Statement-retrieve]]` statements are only effective if `--update`
or `--update-if-missing` are specified on the [[command line]], you can get
different values for variables based upon whether you're updating or not.
(Theoretically, this should not affect the behavior of code that correctly uses
[[environment variables|Environment-variables]].)

## At signs

## Retrieves

* Directories vs regular files.
* "//" preservation.
