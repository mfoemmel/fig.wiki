# `set`

Specifies the value of an environment variable.  Unlike
`[[add|Statement-add]]`/`[[append|Statement-append]]`/`[[path|Statement-path]]`,
this is the whole value.

## Syntax

    config something
        set VARIABLE=value
    end

No whitespace is allowed around the equals sign.  The value can be empty.  No
whitespace is allowed in the value.  At sign ("@") and retrieve variable
substitution is done on the value.
