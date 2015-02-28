# Inspect
> If you haven't already set up the `roy` tool, follow the instructions [here](https://github.com/richardlehane/siegfried/wiki/Building-a-signature-file-with-ROY)

The `roy` tool has an `inspect` command for viewing the contents of signature files, PRONOM reports, and chasing up partial matches. 

Here are some examples of using this command:

## Inspect signature files

`roy inspect` (view contents of your default signature file)

`roy inspect history.gob` (view contents of a particular signature file)

The output of the `inspect` command can be verbose, so dump it into a text file for analysis e.g. `roy inspect > inspect.txt`.

In the contents of this file, you'll see the raw content of the extension matcher (just a map of file extensions to formats), the full set of priorities (the slice at the end of the output), the container matchers (including their component bytematchers) and the main bytematcher (which is where most of the PRONOM signatures reside).

The bytematcher output is probably the most useful, and looks like this:

> BYTE MATCHER

> BOF seqs: 731

> EOF seqs: 87

> BOF frames: 1

> EOF frames: 0

> Total Tests: 1159

> Complete Tests: 891

> Incomplete Tests: 693

> Left Tests: 53

> Right Tests: 527

> Maximum Left Distance: 2032

> Maximum Right Distance: 2558

> Maximum BOF Distance: -1

> Maximum EOF Distance: 131069


## Inspect particular signatures

`roy inspect fmt/1` (view a PRONOM signature)

You will need to have a copy of the relevant PRONOM XML report file in your reports directory for this command to work. You can use the `roy harvest` command to download all PRONOM XML reports.

The output of this command is a representation of byte signatures for the format. For example, the output of `roy inspect fmt/41` is:

> Raw JPEG Stream: 

> (F B:0 seq ffd8ff | WW E:0-65536 seq ffd9)

> (F B:0 seq ffd8ffed | F P:2 seq "Photoshop 3.0\x008BIM" | WW E:0-16000 seq ffd9)



## Inspect partial matches

`roy inspect 10` (this inspect function is used in conjunction with `sf -debug`. In **debug** mode `sf` reports all the raw sequence hits from the bytematcher. You can identify which PUIDs are responsible for these hits by inspecting the strike index with `roy`). 

> Test tree indexes match:

> pronom: fmt/41


# Debug mode

`sf` can be run in debug mode when scanning files (not directories):

`sf -debug file.ext`

![Debug JPEG](http://www.itforarchivists.com/img/debug.jpg)

> {STRIKE Test: [278:0], Offset: 0, Length: 3, Reverse: false, Frame: false, Final: true}

> {STRIKE Test: [300:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [302:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [304:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [306:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [477:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [479:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [1093:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [1095:0], Offset: 0, Length: 4, Reverse: false, Frame: false, Final: false}

> {STRIKE Test: [1084:0], Offset: 42, Length: 3, Reverse: false, Frame: false, Final: true}

> {STRIKE Test: [1084:0], Offset: 66, Length: 3, Reverse: false, Frame: false, Final: true}

> {STRIKE Test: [491:0], Offset: 0, Length: 1, Reverse: true, Frame: false, Final: true}

> {STRIKE Test: [230:0], Offset: 0, Length: 2, Reverse: true, Frame: false, Final: true}

> {STRIKE Test: [667:0], Offset: 907, Length: 2, Reverse: true, Frame: false, Final: true}