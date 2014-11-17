# Siegfried signature files

Siegfried signature files can contain one or more identifiers. Presently there is only one type of identifier (PRONOM) but you can also have multiple identifiers of the same type in a single signature file (e.g. different versions of signatures or different constraints). When you run the `sf` tool, all the identifiers will be listed in the "provenance" block at the head of the results and each identifier will report its results for every file matched.

# Identifiers

Siegfried identifiers sit within signature files. They are sets of signatures with a common identity e.g. PRONOM V79 could be one identifier, and PRONOM V1 could be another.

# Building signature files

The `roy` tool builds siegfried signature files.  

## Setup

Home directory. Reports directory. Droid and container files. PRONOM reports.
`roy harvest`

## Simple

`roy build`