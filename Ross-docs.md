## Git

I've been loosely following this git [branch approach](https://nvie.com/posts/a-successful-git-branching-model/). But with all my development straight on the "develop" branch.

Once you start, suggest creating feature branches off that develop branch, then merging them there, prior to merging with master for releases.

Checkout develop to see the latest code (it's about 50 commits ahead at the moment).

## Creating a new identifier

1. Start by reading this code, that defines the Identifier interface: 
   * [Source `core.go`](https://github.com/richardlehane/siegfried/blob/develop/pkg/core/core.go)
   * [GoDoc](https://godoc.org/github.com/richardlehane/siegfried/pkg/core)

2. Then look at some examples where I've implemented this interface, e.g. Library of Congress: 
   * [LoC pkg](https://github.com/richardlehane/siegfried/tree/develop/pkg/loc) 
   * [LoC GoDoc](https://godoc.org/github.com/richardlehane/siegfried/pkg/loc)
   * [Mimeinfo pkg src](https://github.com/richardlehane/siegfried/tree/master/pkg/mimeinfo)
   * [MimeInfo GoDoc](https://godoc.org/github.com/richardlehane/siegfried/pkg/mimeinfo)

3. Now, before you freak out, thinking I have to implement all these crazy methods for a new Identifier, chill and take a look at:
   * [Source `base.go`](https://github.com/richardlehane/siegfried/blob/develop/internal/identifier/base.go)
   * [GoDoc](https://godoc.org/github.com/richardlehane/siegfried/internal/identifier#Base)

   This is a "base" implementation of an Identifier that does a lot of the heavy lifting and which you can just embed in your own Identifier. This is a pattern I used in all the Identifiers I made (PRONOM, LOC, MIMEInfo). 