# Package Statement Descriptions

One point of frequent confusion revolves around which statements are concerned
with publishing packages, and which are for downloading packages and otherwise
modifying the Fig environment.  The same Fig file can contain both publish
(e.g., `append`, `resource`) and download (e.g., `include`) statements, but you
may not want to use the same dependency file for both publishing a package and
specifying that same package's dependencies, since for example its "build-time"
dependencies may differ from its "include-time" dependencies.  Multiple config
sections may be helpful in organizing these concerns.

## Statements solely related to package creation.

* `[[archive|Statement-archive]]`
* `[[resource|Statement-resource]]`

## Statements solely related to runtime effects.

* `[[command|Statement-command]]`
* `[[retrieve|Statement-retrieve]]`

### Statements that affect environment variables.

* `[[add|Statement-add]]`
* `[[append|Statement-append]]`
* `[[path|Statement-path]]`
* `[[set|Statement-set]]`

## Statements for both publish and run time.

* `[[config|Statement-config]]`
* `[[include|Statement-include]]`
