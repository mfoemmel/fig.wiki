# Package Grammar / Statement Descriptions

One point of frequent confusion revolves around which statements are concerned
with publishing packages, and which are for downloading packages and otherwise
modifying the Fig environment.  The same Fig file can contain both publish
(e.g., `append`, `resource`) and download (e.g., `include`) statements, but you
may not want to use the same dependency file for both publishing a package and
specifying that same package's dependencies, since for example its "build-time"
dependencies may differ from its "include-time" dependencies.  Multiple config
sections may be helpful in organizing these concerns.

## Simplified grammar

A quick summary of the Fig grammar:

    # Shell/Awk/Perl/Ruby/etc.-like comments
    #
    # Order of statements at the file level is NOT significant.
    resource [path | URL]
    archive  [path | URL]

    retrieve VARIABLE->relative/path/to/directory

    config name
        # Order of statements within a config IS significant (except for
        # overrides).
        set VARIABLE=value
        add VARIABLE=value
        override package/version
        include package/version:config
        command "echo some command to run"
    end

The `package/version:config` in the `[[include|Statement-include]]` and
`package/version` in the `[[override|Statement-override]]` above are [[package
descriptors|package descriptor]].

## Statements solely related to package creation.

* `[[archive|Statement-archive]]`
* `[[resource|Statement-resource]]`

## Statements solely related to runtime effects.

* `[[command|Statement-command]]`
* `[[retrieve|Statement-retrieve]]`
* [[environment variable|Statements-environment-variable]]

## Statements for both publish and run time.

* `[[config|Statement-config]]`
* `[[override|Statement-override]]`
* `[[include|Statement-include]]`
