# Siegfried signature files

Siegfried **signature files** can contain one or more identifiers. 

**Identifiers** are sets of signatures with a common identity. Presently there is only one type of identifier (PRONOM) but you can also have multiple identifiers of the same type (e.g. different versions of PRONOM signatures or PRONOM signatures built with different constraints). When you run the `sf` tool, all the identifiers will be listed in the "provenance" block at the head of the results and each identifier will report its results for every file matched.

When `sf` runs, it will default to a standard signature file (usually `pronom.gob`). You can choose a custom signature file with this command:

`sf -sigs=my_custom_sigs.gob FILE`

# Building signature files

The `roy` tool builds siegfried signature files. This tool has four different commands. You can access help for each command with `roy COMMAND -help`. The four commands are:

`roy build`

`roy add`

`roy harvest`

`roy inspect` 

## Setup

Home directory. Reports directory. Droid and container files. PRONOM reports.

`roy harvest`

## Simple

`roy build`