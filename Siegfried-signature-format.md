The Siegfried signature format is implemented using [Go interfaces](http://golang.org/doc/effective_go.html#interfaces_and_types). This has the advantage of being extensible. At the moment Siegfried just uses the TNA's [DROID signatures](http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm), but, if you can adapt other signature formats to Siegfried's interfaces (patterns and frames), then that is all you would need to do to have them picked up by Siegfried's matching engine.

# Patterns
A pattern is a test that is applied to a sequence of bytes. Patterns are expected to be able to test at the beginning and at the end of byte slices (to allow matching in a left or right direction).

See the set of methods you need to implement for a pattern here: [http://godoc.org/github.com/richardlehane/siegfried/pkg/core/bytematcher#Pattern](http://godoc.org/github.com/richardlehane/siegfried/pkg/core/bytematcher#Pattern).

# Frames
A frame encapsulates a pattern with offset information, mediating between the pattern and the bytestream. Offsets can be relative to the start or end of file or relative to a preceding or succeeding frame.

See the set of methods you need to implement for a frame here:
[http://godoc.org/github.com/richardlehane/siegfried/pkg/core/bytematcher#Frame](http://godoc.org/github.com/richardlehane/siegfried/pkg/core/bytematcher#Frame).

# Signatures
Signatures are just slices of frames. The order of Frames within a signature matters if you have frames with preceding or succeeding offsets. 

Here is an example:

[[Frame(BOF<-0,Pattern)][Frame(Frame<-10,Pattern)][Frame(BOF<-*,Pattern)][Frame(0->Frame,Pattern)][Frame(5-10->EOF,Pattern)]]