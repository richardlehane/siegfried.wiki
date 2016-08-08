# Prep

- Update README
- Update CHANGELOG
- Update config - sf version
- `go test github.com/richardlehane/siegfried/cmd/roy` (to update sigs)
- `glide update --update-vendored`
- Commit changes to develop branch

# Git

// make sure configured with `git config --global push.followTags true`

`git checkout master`

`git merge develop`

`git tag -a v1.6.0 -m "see CHANGELOG.md"`

`git push origin master`

`git checkout develop`

(win and deb builds are deployed by CI agents appveyor and travis triggered from the tag)

# Brew

- Fetch latest from mistydemeo/digipres (https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/)
  1. `git checkout master`
  2. `git pull https://github.com/mistydemeo/homebrew-digipres.git master`
- Create new branch for release e.g. `git checkout -b sf143`
- Update siegfried.rb (sha256sum to get hash of tar ball / or `shasum -a 256 ...`)
- Test: brew install ~/Dropbox/programming/projects/siegfried/homebrew-digipres/siegfried.rb
- merge to master (fork)
- Push to github & then pull request

# Announce

Send snippet from Changelog to the Google Group