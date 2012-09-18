# Runtime use

Runtime use is always in effect when you run `fig` if you are not
[[publishing]] or [[querying]].

You can specify what to run on the [[command-line]] by putting it after a pair
of hyphens ("`--`"), or, if the [[config block|config]] you're using has a
`[[command]]` statement in it, you can just let it run.

In both cases, [[command-line expansion]] is performed.

## Explicitly specifying the command

Simply run something like

    fig -- echo foo

If you want to use the values of environment variables after Fig has set them
up, make sure that they are quoted so that the shell doesn't expand them
beforehand.  So, for example, running

    fig -- java -classpath $CLASSPATH ...

will result in any `CLASSPATH` manipulations by Fig being ignored because the
expansion happens before Fig even starts running.  You want to do something
like

    fig -- 'java -classpath $CLASSPATH ...'

You need to specify the above as a single parameter to Fig so that it invokes
the shell to interpret your command.  If you specify this as

    fig -- java -classpath '$CLASSPATH' ...

then the `java` command will recieve a literal `$CLASSPATH` (including the
dollar sign) as a parameter.

## Using commands from packages

If you don't specify a command on the command-line, then any command from the
active configuration in your [[base package]] will be run.  E.g.  given a
`[[package.fig|package definition file]]` in the current directory containing

    config default
        command "echo Hello, I am here!"
    end

running

    fig

will result in the obvious output.  Similarly, with a "fig-example" package
containing

    config build
        command "make"
    end

running

    fig fig-example/version:build

will run the `make` command.

You can give extra parameters to the command using the `--command-extra-args`
option.  Given a [[base package]] like

    config default
        command "echo Hello,"
    end

running

    fig --command-extra-args planet

will result in "Hello, planet" being emitted.
