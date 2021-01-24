# Packaging

The instructions below build fresh packages from git trunk, but you can also use other branches, tags or download a [source snapshot](https://xpra.org/src/) instead.

See also: [building](./Building) and [dependencies](./Dependencies).

Disclaimer: [packaging is hard](https://lwn.net/Articles/829405/)


***


# ![RPM](https://xpra.org/icons/rpm.png)

The spec file can be found here:
https://github.com/Xpra-org/xpra/tree/master/packaging/rpm/xpra.spec


The quick and easy way:

    mkdir -p ${HOME}/rpmbuild/SOURCES/ >& /dev/null
    git clone https://github.com/Xpra-org/xpra
    cd xpra
    python3 ./setup.py sdist --formats=xz
    cp dist/*xz ${HOME}/rpmbuild/SOURCES/
    cp patches/* ${HOME}/rpmbuild/SOURCES/
    rpmbuild -ba ./packaging/rpm/xpra.spec
    ls -s ${HOME}/rpmbuild/RPMS/*/


***


# ![DEB](https://xpra.org/icons/debian.png)

The debian packaging files are all here: [packaging/debian](../tree/master/packaging/debian)

Debian also ships packages, though the "stable" versions are completely out of date, broken and unsupported, [they should not be used](./Distribution Packages)

Assuming that your build system is reasonably up to date, you should be able to build with:

    git clone https://github.com/Xpra-org/xpra
    cd xpra
    ln -sf ./packaging/debian .
    debuild -us -uc -b
