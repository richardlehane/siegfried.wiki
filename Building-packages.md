# Prep

Update readme

Update config

`go test github.com/richardlehane/siegfried/cmd/roy` (update sigs)

# Git

// make sure to do `git config --global push.followTags true`

`git checkout master`

`git merge develop`

`git tag -a v1.6.0 -m "Version 1.6.0"`

`git push origin master`

`git checkout develop`

(win build is triggered from the tag: within github UI update release description from readme, then publish)

# Debian Bintray

Minimal binary packaging following: http://ubuntuforums.org/showthread.php?t=910717

Steps:

1. checkout master
2. build with the brew tag `go install -a -tags brew`
3. in DEBIAN/control: update version and size (use `du -s /usr`)
4. build: `dpkg-deb --build siegfried_1.4.2-1`
5. test: `sudo dpkg -i siegfried_1.4.2-1.deb`
6. clean: `sudo dpkg -r siegfried` to remove
7. rename with _amd64 
8. finally: `gpg --armor --detach-sign siegfried_1.4.2-1_amd64.deb`
9. publish: in bintray, create new version (with release notes) and upload files (selecting wheezy, main, amd64)

# Brew

- Fetch latest from mistydemeo/digipres (https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/)
  1. `git checkout master`
  2. `git pull https://github.com/mistydemeo/homebrew-digipres.git master`
- Create new branch for release e.g. `git checkout -b sf143`
- Update siegfried.rb (sha256sum to get hash of tar ball / or `shasum -a 256 ...`)
- Test: brew install ~/Dropbox/programming/projects/siegfried/homebrew-digipres/siegfried.rb
- Push to github & then pull request