# Siegfried signature files

Siegfried **signature files** can contain one or more identifiers. 

**Identifiers** are sets of signatures with a common identity. Presently there is only one type of identifier (PRONOM) but you can also have multiple identifiers of the same type (e.g. different versions of PRONOM signatures or PRONOM signatures built with different constraints) in a single signature file. When you run the `sf` tool, all the identifiers will be listed in the "provenance" block at the head of the results and each identifier will report its results for every file matched.

When `sf` runs, it will default to a standard signature file (usually `pronom.gob`). You can choose a custom signature file with this command:

`sf FILE -sig custom.gob `

# Building signature files

The `roy` tool builds siegfried signature files. This tool has four different commands. You can access help for each command with `roy COMMAND -help`. The four commands are:

`roy build`

`roy add`

`roy harvest`

`roy inspect` 

## Setup

`roy` is bundled with the windows releases. Simply copy the executable into a location in your PATH. If you are on a different OS, you can compile `roy` if you have [golang](http://www.golang.org) installed. Just use `go install github.com/richardlehane/siegfried/cmd/roy`.

In order to build a signature file, `roy` needs information about the location of DROID and container signature files, as well as PRONOM reports. It also needs to know where the signature file should be loaded from / saved to. The `sf` tool and `roy` both share a **home directory** where all this information is normally located. You can find your home directory by invoking either of those tools with the `-help` flag. You can set a custom home directory for both tools with the `-home` flag.

If you want to build your own signature file, you'll need copies of recent DROID signature and container files in your home directory. You can find these signature files here: [http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm](http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm). By default, the latest files in your home directory will be used. You can apply the `-droid` or `-container` flags to choose specific versions.

In normal usage, the DROID file is only used as a list of all current puids. The XML Report files from the TNA's [PRONOM website](http://apps.nationalarchives.gov.uk/PRONOM/Default.aspx) are preferred as the primary sources for building the signature. In order to build a signature in this way you need copies of all these reports. The `roy harvest` command will download these for you into a **reports directory** within your home directory. This runs fairly quickly but if you are on a slow connection you may find it times out before completion. You can use the timeout flag (`roy harvest -timeout 5m`). You can select a different reports directory with the `-reports` flag. 

You can, if you prefer, build a signature file without reports and using only the DROID file. To do this, set the reports directory to an empty string with `-reports=""`.

So, to recap, if you want to build your own signature file you need to:

1. identify where your **home directory** is located (or select a custom one with the `-home` flag)
2. copy DROID and container files from the TNA's website into that home directory
3. invoke the `roy harvest` command to download PRONOM reports

## Simple

Once you've done all that, simply invoking `roy build` is enough to create a new signature file. This will build a **pronom.gob** file identical to the signature file distributed by the siegfried update service (`sf -update`).

## Customisable

You may, of course, want to do more with your signature file and `roy` has a number of options that you can apply during the build process.

Here is a selection of the flags you can apply:

`roy build -bof 16000` (set a maximum beginning of file offset for sequence matching)

`roy build -eof 8000` (set a maximum end of file offset for sequence matching)

`roy build -noeof` (trim end of file segments from signatures)

`roy build -nocontainer` (build an identifier without container signatures)

`roy build -noreports` (build an identifier using the DROID file alone and not PRONOM XML reports)

`roy build -limit fmt/1,fmt/2,fmt/3` (limit the identifier to certain PUIDs)

`roy build -exclude fmt/1,fmt/2,fmt/3` (exclude PUIDS from the identifier)

`roy build -extend custom-fmt1.xml,custom-fmt2.xml` (add custom signatures in DROID format e.g. using [this utility](http://exponentialdecay.co.uk/sd/index.htm))

`roy build -droid DroidSignatureFile_V10.xml -noreports` (specify a particular DROID file, the noreports flag is useful if you don't have matching PRONOM reports for older versions)

`roy build -container container-signature-2010.xml` (specify a container signature file)

`roy build -nopriority` (build an identifier with no priority rules - this will slow things down but can be useful for debugging e.g. along with `sf -debug FILE`)

## Naming your signature file and your identifier

All of the commands above will work but they will override your default **pronom.gob** file. Given that any of these changes are changing the PRONOM signatures, you should use a different signature name and a different identifier name.

For example:

`roy build -name speedy -bof 131072 speedy.gob`

The last part **speedy.gob** is the signature name and the `-name` flag names the identifier.

## One signature file, multiple identifiers

One signature file can contain one or more identifiers. Siegfried's design means you can add additional identifiers without incurring significant runtime cost (i.e. a second identifier won't double the matching time). The main purpose of this feature is to enable future support for additional signature formats. But you may want to build signature files with multiple identifiers representing different flavours of PRONOM: for example to view changes in signature files over time or to test the likely effects of a range of different signature customisations at once. 

To create a signature file with multiple identifiers you first use `roy build` to create a signature file with one identifier and then `roy add` to add additional identifiers.

For example:

`roy build -name latest -nocontainer history.gob` (build a signature file with the latest version of DROID but without containers)
`roy add -name "version 10" -droid DroidSignatureFile_Version10.xml -noreports -nocontainer history.gob` (add an additional identifier with an older signature file. Use `-noreports` if you don't have old PRONOM XML reports lying around.)

## Inspecting your handiwork

`roy` also has an `inspect` command for viewing the contents of signature files, PRONOM reports, and chasing up test sequences. Here are some examples of using this command:

`roy inspect` (view contents of your default signature file)

`roy inspect history.gob` (view contents of a particular signature file)

`roy inspect fmt/1` (view a PRONOM XML report - use `roy harvest` before running this command)

`roy inspect 10` (this inspect function is used in conjunction with `sf -debug`. In **debug** mode `sf` reports all the raw sequence hits from the bytematcher. You can identify which PUIDs are responsible for these hits by inspecting the strike index with `roy`). 
