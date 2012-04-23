# Runtime use

Runtime use is always in effect when you run `fig` if you are not
[[publishing|Usage-publishing]] or [[querying|Usage-querying]].

You can specify what to run on the [[command-line]] by putting it after a pair
of hyphens ("`--`"), or, if the [[config block|Statement-config]] you're using
has a `[[command|Statement-command]]` statement in it, you can just let it run.

## Explicitly specifying the command

Simply run something like

    fig -- echo foo

If you want to use the values of environment variables after Fig has set them
up, make sure that they are quoted so that the shell doesn't expand them
beforehand.  So, for example, running

    fig -- java -classpath $CLASSPATH ...

will result in any `CLASSPATH` manipulations by Fig being ignored because the
expansion happens before Fig even starts running.  You want to do something like

    fig -- java -classpath '$CLASSPATH' ...

## Using commands from packages

If you don't specify a command on the command-line, then any command from the
active configuration in your [[base package|Package-Base]] will be run.  E.g.
given a `package.fig` in the current directory containing

    config default
        command "echo Hello, I am here!"
    end

running

    fig

will result in the obvious output.  Similarly, with a "fig-example" package containing

    config build
        command "make"
    end

running

    fig fig-example/version:build

will run the `make` command.

You can give extra parameters to the command using the `--command-extra-args`
option.  Given a [[base package|Package-Base]] like

    config default
        command "echo Hello,"
    end

running

    fig --command-extra-args planet

will result in "Hello, planet" being emitted.


