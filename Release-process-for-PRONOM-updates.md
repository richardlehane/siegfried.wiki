When PRONOM is updated, the process for updating siegfried is:

1. Copy latest release from [https://github.com/exponential-decay/skeleton-test-suite/releases](https://github.com/exponential-decay/skeleton-test-suite/releases)

2. Copy PRONOM reports, DROID signature files, and the skeleton test suite into the appropriate parts of siegfried's source tree (within the `/cmd/roy/data` and `/cmd/sf/testdata` directories)

3. Run the `roy` tests to rebuild siegfried's signature file (pronom.sig) and then run the `sf` tests to check against the new test suite

4. Copy the fresh siegfried signature file into the itforarchivists.com source directory and do a Google Appengine push to update "Try Siegfried" as well as the `-update` service.