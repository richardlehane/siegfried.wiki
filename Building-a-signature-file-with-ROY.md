# Siegfried signature files

Siegfried **signature files** can contain one or more identifiers. 

**Identifiers** are sets of signatures with a common identity. Presently there is only one type of identifier (PRONOM) but you can also have multiple identifiers of the same type (e.g. different versions of PRONOM signatures or PRONOM signatures built with different constraints). When you run the `sf` tool, all the identifiers will be listed in the "provenance" block at the head of the results and each identifier will report its results for every file matched.

When `sf` runs, it will default to a standard signature file (usually `pronom.gob`). You can choose a custom signature file with this command:

`sf FILE -sig custom.gob `

# Building signature files

The `roy` tool builds siegfried signature files. This tool has four different commands. You can access help for each command with `roy COMMAND -help`. The four commands are:

`roy build`

`roy add`

`roy harvest`

`roy inspect` 

## Setup

In order to build a signature file, `roy` needs information about the location of DROID and container signature files, as well as PRONOM reports. It also needs to know where the signature file should be loaded from, or saved to. The `sf` tool and `roy` both share a home directory where all this information is normally located. You can find your home directory by invoking either of those tools with the `-help` flag. You can set a custom home directory for both tools with the `-home` flag.

If you want to build your own signature file, you'll need copies of recent DROID signature and container files in your home directory. You can find these signature files here: [http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm](http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm). By default, the latest files in your home directory will be used. You can use the `-droid` or `-container` files to override this and choose a specific version for both files.

Reports directory. PRONOM reports.

`roy harvest`

## Simple

`roy build`