# Gotchas

## A `[[set|Statement-set]]` statement will override a `--set` option

The [[command-line]] options are processed prior to the loading of the [[base package|Package-Base]].  This means that, given a `package.fig` containing

    config default
        set TEST=package.fig
    end

running

    fig --set TEST=command-line --get TEST

will output "package.fig".
