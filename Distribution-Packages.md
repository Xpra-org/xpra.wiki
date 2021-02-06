### And why you should avoid them

Apart from the obvious danger of running versions without any security updates, there are other problems with downstream packages:
* often unusable builds, ie: [fedora : invalid mode 'start'](https://bugzilla.redhat.com/show_bug.cgi?id=1583319)
* invalid and unnecessary package dependencies (ie: `Fedora`)
* enabling untested options or dangerous codecs (all distros)
* missing features (ie: HTML5 with Debian packages)
* gratuitous patching, causing breakage [ie: Debian arm builds were unusable for years](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=921700)
etc

See also: [list of currently supported versions of xpra](./Versions).

You can download the official packages [here](https://github.com/Xpra-org/xpra/wiki/Download).

----

### Specific Distributions
A great explanation of the Debian / Ubuntu packaging mess can be found here: [​Matthew Garrett: There's more than one way to exploit the commons](https://mjg59.dreamwidth.org/41085.html) and also here: [Debian Distribution-Specific Issues](https://madaidans-insecurities.github.io/linux.html#debian).

The problems with the Ubuntu packages are so severe that they have [their own wiki page](./Distribution-Packages-Ubuntu)

Debian's hand waving about backports is rightfully ignored here.

----

For more details on just how dire the situation is, please see the [original version of this page](https://www.xpra.org/trac/wiki/Packaging/DistributionPackages)
which used to keep track of severe issues in mode detail.
