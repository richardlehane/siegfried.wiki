# Format Sets

One of the v1.1 features will be format sets. This is a convenience mechanism to support signature customisation with `roy`. You can currently use roy's `-limit` and `-exclude` flags with comma-separated lists of puids to limit your signature to a selection of puids or exclude a selection of puids. The new sets feature will make these flags a bit more functional by allowing commands like:

`roy -limit @pdf`

or

`roy -exclude @pdfa,@pdfx,@pdfe`

This feature is quite simple: it just looks at any json files in a "sets" directory for definitions of format sets. Any formats with the '@' prefix are expanded to the contents of those sets. Here is [an example of a sets file for pdf](https://github.com/richardlehane/siegfried/blob/master/cmd/roy/data/sets/pdf.json). The design is recursive: you can include sets within larger sets. You can also refer to sets across set files (so could create a separate 'office.json' file that has references to the pdf sets).

## Where you can help

You've probably guessed by now but defining these sets is a bit tedious! I'd love to be able to have commands like `roy -limit @media` but this, for example, means trawling through PRONOM and identifying and categorising all the audio-visual formats. So, if you've got a bit of spare time and can categorise a corner of PRONOM into a sets file... I'd really appreciate it :)



