# Do a deep scan of PDFs

PRONOM is geared towards single, canonical identifiers for files. In some cases, however, we might like to know all the matching signatures for a file type e.g. a PDF/X file will also have a PDF version (e.g. 1.6). We can retrieve this information with `sf` if we turn off signature prioritisation with `roy build -nopriority`. Scanning in nopriority mode can take a long time. We can speed this up if we limit the signature file to only the PDF signatures:

`roy build -limit @pdf -nopriority -name pdfscan pdfscan.sig`

Running this with `sf -sig pdfscan.sig DIR` will give us all the matching signatures for PDFs in that directory.

But what happens if that directory also contains other file types? We'll end up with a lot of unknowns that we might not want in our output. Let's filter these out by creating a second signature file that just isolates PDF files:

`roy build -limit @pdfcore -name pdffilter pdffilter.sig`

The @pdfcore set doesn't contain wildcard PDF signatures like PDF/A so runs a lot faster than a full PDF signature set. We can then run this filter over our directory, piping all the PDF files to a second process that does the full PDF scan (the `known` flag means we just emit filenames and the `-` at the end of the second command ranges over that list):

`sf -sig pdffilter.sig -known DIR | sf -sig pdfscan.sig -`