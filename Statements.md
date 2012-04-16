# Package Statement Descriptions

One point of frequent confusion revolves around which statements are concerned
with publishing packages, and which are for downloading packages and otherwise
modifying the Fig environment.  The same Fig file can contain both publish
(e.g., `append`, `resource`) and download (e.g., `include`) statements, but you
may not want to use the same dependency file for both publishing a package and
specifying that same package's dependencies, since for example its "build-time"
dependencies may differ from its "include-time" dependencies.  Multiple config
sections may be helpful in organizing these concerns.

* [[Statement-add|`add`]]
* [[Statement-append|`append`]]
* [[Statement-archive|`archive`]]
* [[Statement-command|`command`]]
* [[Statement-config|`config`]]
* [[Statement-include|`include`]]
* [[Statement-path|`path`]]
* [[Statement-resource|`resource`]]
* [[Statement-retrieve|`retrieve`]]
* [[Statement-set|`set`]]
