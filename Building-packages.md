# Deb

Try: 
  
    https://github.com/Debian/dh-make-golang
    https://people.debian.org/~stapelberg//2015/07/27/dh-make-golang.html
On a digital ocean debian wheezy droplet:

_install debhelper, dh-golang, and relevant archivematica go pkgs_

    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:archivematica/go
    sudo nano /etc/apt/sources.list.d/archivematica-go-wheezy.list (change wheezy to trusty)
    sudo nano /etc/apt/sources.list (add line deb http://http.debian.net/debian wheezy-backports main)
    sudo apt-get update
    sudo apt-get install build-essential debhelper dh-make dh-golang quilt golang-richardlehane-match-dev golang-richardlehane-mscfb-dev

_grab latest release and unpack_

    wget https://github.com/richardlehane/siegfried/archive/v1.1.0.tar.gz
    mv v1.1.0.tar.gz siegfried-v1.1.0.tar.gz
    tar xvzf siegfried-v1.1.0.targ.gz
    cd siegfried-v1.1.0

_build ??_

    ?? 
    dpkg-buildpackage -us -uc

# Brew

- Fetch latest from mistydemeo/digipres (https://help.github.com/articles/merging-an-upstream-repository-into-your-fork/)
- Create new branch for release
- Update siegfried.rb (sha256sum to get hash of tar ball)
- Test: brew install ~/Dropbox/programming/projects/siegfried/homebrew-digipres/siegfried.rb
- Push to github & then pull request