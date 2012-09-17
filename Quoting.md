Unquoted and double quoted expressions behave identically except that single quotes need to be escaped when unquoted.

fig -- echo 'foo bar'         => «foo bar»
fig -- echo '"foo bar"'       => «"foo bar"»
fig -- echo "'foo bar'"       => «'foo bar'»
fig -- echo '\"foo bar\'"'"   => «"foo bar'»

What happens with `fig --set 'foo=" bar'`?

Cannot break:

    command "/bin/bash -c 'CHROME_VERSION_EXTRA=DRW Chromium --user-data-dir=$HOME/.config/drw-chromium --disable-translate --no-first-run --disable-sync --disable-backing-store-limit'"
