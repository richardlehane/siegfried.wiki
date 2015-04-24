# Format Sets

One of the v1.1 features will be format sets. This is a convenience mechanism to support signature customisation with `roy`. You can currently use roy's `-limit` and `-exclude` flags with comma-separated lists of puids to limit your signature to a selection of puids or exclude a selection of puids. The new sets feature will make these flags a bit more functional by allowing commands like:
`roy -limit @pdf`
or
`roy -exclude @pdfa,@pdfx,@pdfe`

