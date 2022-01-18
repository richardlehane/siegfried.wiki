# Release process for siegfried updates

## Update signatures
 
- http://tika.apache.org/download.html 
- https://freedesktop.org/wiki/Software/shared-mime-info/ 
- http://www.loc.gov/preservation/digital/formats/fdd/fdd_xml_info.shtml 
- http://www.nationalarchives.gov.uk/aboutapps/pronom/droid-signature-files.htm 

## Prep

- Update README
- Update CHANGELOG
- Update config - sf version
- `go generate` (in github.com/richardlehane/siegfried/cmd/roy folder, to update sigs)
- `go get -u` // update dependencies
- `go mod tidy` // clean cruft
- `go mod vendor` // update vendor dir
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

1. Copy latest:
  - release-notes.xml
  - droid.xml
  - container.xml

2. Harvest PRONOM and build skeleton suite with: https://github.com/richardlehane/builder

3. Download the new release from builder and copy release notes, PRONOM reports, DROID signature files, and the skeleton test suite into the appropriate parts of siegfried's source tree (within the `/cmd/roy/data` and `/cmd/sf/testdata` directories)

4. Run `go generate` in the `cmd/roy` directory to rebuild siegfried's signature files (default.sig and archivematica.sig) and sets; then run the `sf` tests to check against the new test suite

5. Some files in the skeleton suite fail (not because of sf issue!). These files should be deleted to allow the tests to pass:

  - fmt-62-signature-id-78.xlw (this skeleton file is identical to the fmt-61)
  - fmt-1157-signature-id-1539.nfo ([reported here](https://github.com/exponential-decay/skeleton-test-suite-generator/issues/11))
  - fmt-1187-container-signature-id-21010.template ([reported here](https://github.com/exponential-decay/skeleton-container-test-suite-generator/issues/7))
  - fmt-1348-container-signature-id-43020.rfa ([reported here](https://github.com/exponential-decay/skeleton-container-test-suite-generator/issues/7))
  - fmt-1502-container-signature-id-57000.psz ([reported here](https://github.com/exponential-decay/skeleton-container-test-suite-generator/issues/7))
  - fmt-1518-container-signature-id-22810.spp ([reported here](https://github.com/exponential-decay/skeleton-container-test-suite-generator/issues/7))
  - x-fmt-244-container-signature-id-4090.mpp ([reported here](https://github.com/exponential-decay/skeleton-container-test-suite-generator/issues/7))

6. Copy the fresh signature file and sets into the itforarchivists.com source directory and do a Google Appengine push to update "Try Siegfried" as well as the `-update` service.