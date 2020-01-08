# Git

I've been loosely following this git approach: https://nvie.com/posts/a-successful-git-branching-model/
But with all my development straight on the "develop" branch.
Once you start, suggest creating feature branches off that develop branch, then merging them there, prior to merging with master for releases.
Checkout develop to see the latest code (it's about 50 commits ahead at the moment).

# Creating a new identifier

1. Start by reading this code, that defines the Identifier interface: https://github.com/richardlehane/siegfried/blob/develop/pkg/core/core.go

2. Then look at some examples where I've implemented this interface, e.g. Library of Congress: https://github.com/richardlehane/siegfried/tree/develop/pkg/loc and mimeinfo: https://github.com/richardlehane/siegfried/tree/master/pkg/mimeinfo