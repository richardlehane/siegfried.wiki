# Scanning commands

> Siegfried is a command line tool. If you aren't an expert at using the command prompt, never fear... here are some good guides to get you started: [Windows](http://www.cs.princeton.edu/courses/archive/spr05/cos126/cmd-prompt.html), [OSX](http://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line) or [Linux](http://linuxcommand.org/)

## Scanning files

Scanning a file with siegfried just involves navigating to the right directory (using the `cd` command) and running:

    sf file.ext

## Scanning directories

You can scan the whole contents of directories by simply providing a directory rather than a file as the first argument:

    sf DIR

By default, siegfried will descend down into all the subdirectories of that directory. You may not want this (especially if it is a large directory) and can provide a `-nr` flag (for "no recurse") like so:

    sf -nr DIR

> _Tip:_ Because `sf` is run from the command line, you can use the standard `ctrl-C` key combination to kill the command if you accidentally start descending down a really big directory tree. This will work on all platforms.

## Other commands

That's really the guts of it. If you can master the commands above, you've mastered siegfried! Well done.

There are a few other useful commands:

    sf -help     // useful if you can't access this wiki!
    sf -version  // does what you would expect :)
    sf -sig custom.gob file.ext // set a custom signature file to be used during the scan
    sf -home c:\CustomHome -sig custom.gob file.ext // you can also set a custom home location, for your custom signature file

