# Release process for siegfried updates

## Update signatures
 
- http://tika.apache.org/download.html (current to 1.16)
- https://freedesktop.org/wiki/Software/shared-mime-info/  (current to 1.7)
- http://www.loc.gov/preservation/digital/formats/fdd/fdd_xml_info.shtml (current to 14 July 17)
- http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm (v 90)

## Prep

- Update README
- Update CHANGELOG
- Update config - sf version
- `go test github.com/richardlehane/siegfried/cmd/roy` (to update sigs)
- `glide update`
- Commit changes to develop branch

## Git

// make sure configured with `git config --global push.followTags true`

`git checkout master`

`git merge develop`

`git tag -a v1.6.0 -m "see CHANGELOG.md"`

`git push origin master`

`git checkout develop`

(win and deb builds are deployed by CI agents appveyor and travis triggered from the tag)

## Brew

- Fetch latest from mistydemeo/digipres (https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/)
  1. `git checkout master`
  2. `git pull https://github.com/mistydemeo/homebrew-digipres.git master`
- Create new branch for release e.g. `git checkout -b sf143`
- Update siegfried.rb (sha256sum to get hash of tar ball / or `shasum -a 256 ...`)
- Test: brew install ~/Dropbox/programming/projects/siegfried/homebrew-digipres/siegfried.rb
- merge to master (fork)
- Push to github & then pull request

## Announce

Send snippet from Changelog to the Google Group

# Release process for PRONOM updates

When PRONOM is updated, the process for updating siegfried is:

1. Copy latest release-notes.xml

## If Ross has updated his skeleton suite:

2. Copy latest release from [https://github.com/exponential-decay/skeleton-test-suite/releases](https://github.com/exponential-decay/skeleton-test-suite/releases)

3. Copy PRONOM reports, DROID signature files, and the skeleton test suite into the appropriate parts of siegfried's source tree (within the `/cmd/roy/data` and `/cmd/sf/testdata` directories)

4. Run the `roy` tests to rebuild siegfried's signature files (default.sig and archivematica.sig) and sets; then run the `sf` tests to check against the new test suite

5. Copy the fresh siegfried signature file into the itforarchivists.com source directory and do a Google Appengine push to update "Try Siegfried" as well as the `-update` service.

## Otherwise:

Check if Andy has updated the skeleton suite within nanite (https://github.com/openpreserve/nanite). If so, grab that, latest DROID file, latest container file, do a `roy harvest`, and follow rest per above.

## Alternatively (have to do it all myself!):

Copy lastest DROID and container signature files, do a `roy harvest`, *build a fresh skeleton suite*, and follow rest per above.