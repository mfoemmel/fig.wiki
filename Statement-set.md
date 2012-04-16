# `set`

Specifies the value of an environment variable.  Unlike
[[Statement-add|`add`]]/[[Statement-append|`append`]]/[[Statement-path|`path`]],
this is the complete value.

## Syntax

    config something
        set VARIABLE=value
    end

No whitespace is allowed around the equals sign.  The value can be empty.  No
whitespace is allowed in the value.  At sign ("@") and retrieve variable
substitution is done on the value.
