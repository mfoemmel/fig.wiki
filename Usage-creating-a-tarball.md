# Creating a tarball out of Fig packages.

Getting files out of Fig so that they can be used elsewhere requires some abuse
of Fig.  Fig was designed to have your code run under it, with the filesystem
managed in a way that you don't care about and your programs locating things by
environment variables.

## Requirements for your dependencies

You can't depend upon arbitrary package and get its contents as if it were a
tarball.  Anything that you want from the package must be directly referenced
from an environment variable or be in a subdirectory that is referenced by an
environment variable.

Given a package defined as

    resource documentation/vitally-important-instructions.txt
    config default
    end

there is no way for you depend upon the package and to get at
`vitally-important-instructions.txt`.  You have to have the package give you a
handle on the things that you want, e.g.

    resource documentation/vitally-important-instructions.txt
    config default
        DOCUMENTATION=@/documentation
    end

This has to be the case all the way up the dependency chain; your dependencies'
dependencies' dependencies need to give you these hooks.

## Requirements for your base package

In your [[base package|Package-Base]], you need to one, declare your
dependencies, and two, tell Fig where to put files.

There's nothing unusual about the former; you just use
`[[include|Statement-include]]` statements.

    config default
        include dependency-one/whatever-version
        include dependency-two/whatever-version:someconfig
        include dependency-three/whatever-version
    end

Specifying where to put files requires a bit of planning.  In a simple world
where you know there are no conflicting file names, you can just give a flat
layout in your `[[retrieve|Statement-retrieve]]` statements.  Common cases
would be for programs that should be in the `PATH` and jar files that should be
in `CLASSPATH`

    retrieve PATH->bin
    retrieve CLASSPATH->lib/jars
    config default
        include ...
        include ...
        include ...
        ...
    end

## Building the tarball

    (cd mystuff-v1.2.3 && fig --update --file ../package.fig)
    tar zktf mystuff-v1.2.3.tar.gz mystuff-v1.2.3

## Requirements for your run time

Set up variables required by your dependencies.  Problems with "`--`" variables.
