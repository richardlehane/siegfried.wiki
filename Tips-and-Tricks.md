# Filtering and deep scanning PDF files

PRONOM is geared towards finding single, canonical identifiers for files. In certain circumstances, however, we might like to know all the matching signatures for a particular file type e.g. a PDF/X file will also have a PDF version (e.g. 1.6) and we might want that additional information.

We can get all matching signatures with `sf` if we turn off signature prioritisation (the system that tells us which signatures take priority over other signatures) with `roy build -nopriority`. But scanning in nopriority mode can take a _long_ time. We can speed this up if we limit the signature file to only the PDF signatures:

`roy build -limit @pdf -nopriority -name pdfscan pdfscan.sig`

Running this with `sf -sig pdfscan.sig DIR` will give us all the matching signatures for PDFs in that directory. But what happens if that directory also contains other file types? In that case, we'll end up with a lot of UNKNOWNs that we might not want in our output. Let's filter these out by creating a second signature file that just isolates PDF files:

`roy build -limit @pdfcore -name pdffilter pdffilter.sig`

The @pdfcore set doesn't contain wildcard PDF signatures like PDF/A so runs a lot faster than a full PDF signature set. We can then run this filter over our directory, piping all the PDF files to a second `sf` process that does the full PDF scan (the `known` flag means we just emit filenames and the `-` at the end of the second command ranges over that list):

`sf -sig pdffilter.sig -known DIR | sf -sig pdfscan.sig -`

# Using JQ to isolate errors and warnings

[jq](https://stedolan.github.io/jq/) is a command line tool for processing JSON. Since JSON is one of the outputs supported by `sf`, you can use `jq` (or [miller](http://johnkerl.org/miller/) if you prefer working with CSV) to process `sf` output.

For example, the following `jq` command will isolate all the error and warning information from `sf` results:

`sf -json DIR | jq '.files[] | select(.errors!="" or .matches[].warning!="") | .filename, .errors, .matches[].warning'`