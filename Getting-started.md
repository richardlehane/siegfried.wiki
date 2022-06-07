# Installing siegfried

## On Windows

If you are on a Windows system (32-bit or 64-bit), the easiest way to install siegfried is to:

1. download the latest install package from the [releases page](https://github.com/richardlehane/siegfried/releases) and 
2. copy the executable files into a location in your system's path. 

> E.g. create a `c:\utils` folder and copy the executable files (`sf.exe` and `roy.exe`) there. Follow this [guide](http://www.computerhope.com/issues/ch000549.htm) to add `c:\utils` to your system's path.

You should now be able to run `sf` from the [command prompt](http://windows.microsoft.com/en-au/windows-vista/open-a-command-prompt-window).

### Installing the latest signature file

In order to start identifying files, you will need to install a signature file. `sf` has an update service to manage this. 

Type `sf -update` at the command prompt and `sf` will download the latest PRONOM signature file to a "siegfried" folder in your user directory (e.g. `c:\Users\richardlehane\siegfried`)

#### Non-PRONOM signatures

You can also use the `sf -update` command to download/update non-PRONOM signatures. Options are: _"loc", "tika", "freedesktop", "pronom-tika-loc", "deluxe" and, "archivematica"._

To update a non-PRONOM signature, include the signature name as an argument after the flags e.g. `sf -update freedesktop`. 

This command will overwrite 'default.sig', the default signature file that `sf` uses. You can preserve your default signature file by providing an alternative `-sig` target e.g. `sf -sig notdefault.sig -update loc`. 

If you use one of the signature options as a filename (with or without a .sig extension), you can omit the signature argument i.e. `sf -update -sig loc.sig` is equivalent to `sf -sig loc.sig -update loc`. 

> _Troubleshooting:_ If you are having trouble downloading the signature file (e.g. because of a corporate proxy or system security settings), you can manually install the latest signature by downloading [this file](http://www.itforarchivists.com/siegfried/latest), renaming it "default.sig", and copying it into a "siegfried" folder in your user directory. If you need to change your home directory, you can do so and can use any alternate directory, but will need to include `sf -home ALTERNATE_HOME_DIR` for every `sf` command you run.

**Congratulations, you are all set up and can start [identifying files](https://github.com/richardlehane/siegfried/wiki/Identifying-file-formats)!**

***

## On OSX and Linux

The simplest way to install on OSX and Linux (ubuntu), is to use the [brew](http://brew.sh/) or ubuntu packages.

### Mac Homebrew (or [Linuxbrew](http://brew.sh/linuxbrew/)):

    brew install richardlehane/digipres/siegfried

> The original recipe was contributed by [@mistydemeo](https://github.com/mistydemeo).

### Ubuntu/Debian (64 bit):

    curl -sL "http://keyserver.ubuntu.com/pks/lookup?op=get&search=0x20F802FE798E6857" | gpg --dearmor | sudo tee /usr/share/keyrings/siegfried-archive-keyring.gpg
    echo "deb [signed-by=/usr/share/keyrings/siegfried-archive-keyring.gpg] https://www.itforarchivists.com/ buster main" | sudo tee -a /etc/apt/sources.list.d/siegfried.list
    sudo apt-get update && sudo apt-get install siegfried

> _Troubleshooting:_ [bintray.com](bintray.com) is to be sunset 1 May 2021. Users of the 64-bit Ubuntu/Debian install may experience some disruption following this approach. Work is in progress to find a new host and packaging process for the project.

### FreeBSD:

    pkg install siegfried

***

## Installing from source

To install from source, first download and install [golang](https://golang.org/dl/). For help setting Go up, read the [Getting Started guide](http://golang.org/doc/install).

Make sure that `$GOPATH` is correctly setup and `$GOPATH/bin` is visible on your $PATH. The commands below will use Go to build and install `sf` and `roy` in `$GOPATH/bin`.

Downloading and building `sf` and `roy` is done with:

    go install github.com/richardlehane/siegfried/cmd/sf@latest
    go install github.com/richardlehane/siegfried/cmd/roy@latest

If you prefer not to setup `$GOPATH/bin` then copy your fresh binaries from there to somewhere suitable that is in your system's path (e.g. create a `$HOME/bin` folder and add the line `PATH=$PATH:$HOME/bin` to your `$HOME/.profile` file). 

### Completing the install with a new signature file

Install the latest signature file using `sf -update` to download the latest signature from the https://www.itforarchivists.com/ update service (the complete download options are the same as [for Windows users](https://github.com/richardlehane/siegfried/wiki/Getting-started/_edit#installing-the-latest-signature-file) above).

[Next up: Identifying file formats](https://github.com/richardlehane/siegfried/wiki/Identifying-file-formats)
