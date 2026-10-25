# Distribution Packages

> Why Xpra recommends its official repositories instead of packages maintained
> by Linux distributions.

> [!WARNING]
> Xpra provides remote access and usually grants access to the user's home
> directory and applications. Do not run obsolete packages with known security
> issues. Install a [supported version from the official repositories](https://xpra-org.github.io/xpra/Download/Linux.html).

## Why downstream packages should be avoided

Apart from the obvious danger of running versions without any security updates, there are other problems with downstream packages:
- Unusable Xorg configurations in Debian variants.
- Broken builds, such as Fedora's [invalid `start` mode](https://bugzilla.redhat.com/show_bug.cgi?id=1583319).
- Invalid and unnecessary dependencies, including this
  [Fedora example](https://github.com/Xpra-org/xpra/issues/4035#issuecomment-1895528484).
- Untested options or unsafe codecs enabled by default.
- Missing features, such as the HTML5 client in Debian packages.
- Downstream patches that cause regressions—for example,
  [Debian ARM builds were unusable for years](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=921700).

See the [currently supported Xpra versions](./Versions) and
[download the official packages](https://xpra-org.github.io/xpra/Download/Linux.html).

There is a very clear parallel to be made between [security issues in vendor kernels](https://ciq.com/blog/why-a-frozen-linux-kernel-isnt-the-safest-choice-for-security/) and the lack of updates to downstream xpra packages - with the same consequences for users.

## Distribution-specific notes
A great explanation of the Debian / Ubuntu packaging mess can be found here: [​Matthew Garrett: There's more than one way to exploit the commons](https://mjg59.dreamwidth.org/41085.html) and also here: [Debian Distribution-Specific Issues](https://madaidans-insecurities.github.io/linux.html#debian).

The problems with Ubuntu packages are severe enough to have
[their own wiki page](./Distribution-Packages-Ubuntu).

Debian's hand waving about backports is rightfully ignored here.

## Historical comparisons

These snapshots compare the Xpra release current at the time with versions
shipped by common distributions. They are retained as historical evidence.

<details>
  <summary>6.x comparison — August 2026</summary>

This table was generated on 2026-08-02, when 5.1.6 was the latest LTS version
and 6.5.2 was the latest stable version. [Ubuntu releases with standard
support](https://wiki.ubuntu.com/Releases) and [Debian releases with regular or
LTS support](https://www.debian.org/releases/) are included; paid extended
support releases are not.

> [!CAUTION]
> Versions older than 5.1.6 on the LTS branch or 6.5.1 on the stable branch are
> **dangerous**. They are vulnerable to [serious known
> CVEs](https://github.com/Xpra-org/xpra/blob/master/docs/SECURITY.md#known-issues).

| Distribution | Variant | Version Shipped | Known Issues |
| :----------- | :------ | :-------------- | :----------- |
| Fedora | 43 and 44 | [6.5.1](https://packages.fedoraproject.org/pkgs/xpra/xpra/) | Good: only one stable update behind |
| Ubuntu | Jammy aka 22.04 | [3.1](https://packages.ubuntu.com/jammy/xpra) | Unsupported upstream since August 2023; incompatible with Xpra 6.x |
| Ubuntu | Noble aka 24.04 | [3.1.5](https://packages.ubuntu.com/noble/xpra) | Unsupported upstream since August 2023; [known to be broken with its Pillow version](https://bugs.launchpad.net/ubuntu/+source/xpra/+bug/2083096) |
| Ubuntu | Resolute aka 26.04 | [Not packaged](https://packages.ubuntu.com/xpra) | Not available from the distribution |
| Debian | Bullseye aka 11 | [3.0.13](https://packages.debian.org/bullseye/xpra) | Unsupported upstream since October 2021, **dangerous** |
| Debian | Bookworm aka 12 | [3.1.3](https://packages.debian.org/bookworm/xpra) | Unsupported upstream since August 2023; incompatible with Xpra 6.x |
| Debian | Trixie aka 13 | [Not packaged](https://tracker.debian.org/pkg/xpra/news/) | Removed from testing in April 2024 and absent from the release |
| Gentoo | Stable | [6.2.5-r1](https://packages.gentoo.org/packages/x11-wm/xpra) | Unsupported upstream since April 2025 |
| Gentoo | Testing | [6.4.4](https://packages.gentoo.org/packages/x11-wm/xpra) | Unsupported upstream since June 2026 |
| Arch | n/a | [6.4.4](https://archlinux.org/packages/extra/x86_64/xpra/) | Unsupported upstream since June 2026; flagged out of date |
</details>

<details>
  <summary>5.x comparison — May 2024</summary>
 
This table was generated on the 2024-05-24 when 5.0.8 was the latest LTS version available. (6.0.1 released the day before)
| Distribution | Variant         | Version Shipped | Known Issues |
| :----------- | :-------------- | :-------------- | :----------- |
|Fedora        |39 and 40        | ​5.0.6           | Not too old, but the packaging [needs updating](https://github.com/Xpra-org/xpra/issues/4035)|
|Ubuntu        |​Focal aka 20.04  | 3.0.6           | 4 years without any fixes, numerous serious issues, **dangerous**|
|Ubuntu        |​Jammy aka 22.04  | ​3.1             | Outdated version from a dead branch, likely unusable anyway |
|Ubuntu        |​Noble aka 24.04  | 3.1.5	   | Outdated version from a dead branch, 1 year's worth of updates missing when released|
|Debian        |​Buster           | ​2.4.3           | 5 years without any fixes, **dangerous**|
|Debian        |​Bullseye         | ​3.0.13          | 3.5 years without any fixes, **dangerous**|
|Debian        |​Bookworm         | ​3.0.13          | 3.5 years without any fixes, **dangerous**|
|Gentoo        |​Stable           | ​4.4.5           | Not a stable version, 1 year out of date|
|Gentoo        |​Testing          | ​4.4.6           | 1 year out of date|
|​Arch          |n/a              | ​6.0             | Great: fully up to date|
</details>

<details>
  <summary>3.0 comparison — January 2020</summary>
 
This table was generated on the 2020-01-17 when 3.0.5 was the latest LTS version available.
| Distribution | Variant | Version Shipped | Known Issues |
| :----------- | :------ | :-------------- | :----------- |
|Fedora        |30 and 31| ​3.0.3           | OK: 3.0.5 in testing, their packaging unmercifully conflicts with the packages from xpra.org, also contains invalid and unnecessary dependencies|
|Ubuntu        |​Xenial aka 16.04| ​0.15.8   | over 4 years without any fixes, many known bugs and security vulnerabilities - do not use, very dangerous, missing components, etc|
|Ubuntu        |​Bionic aka 18.04| ​2.1.3    | 2.5 years without any fixes, numerous serious issues, dangerous|
|Ubuntu        |​Eoan aka 19.10|	​2.4.3	   |buggy, 14 months without any fixes|
|Debian        |​Buster   | ​2.4.3           |buggy, 14 months without any fixes|
|Debian        |​Stretch  | ​0.17.6          |3.5 years out of date, many known bugs and security vulnerabilities - do not use, very dangerous, missing components, etc|
|Gentoo        |​Stable   | ​2.2.2           |Dire: 2 years out of date!|
|Gentoo        |​Testing  | ​3.0.2           |Missing some important fixes, dubious patches applied|
|​Arch          |n/a      | ​3.0.5           |Great: fully up to date|
</details>

<details>
  <summary>1.0 comparison — March 2017</summary>

This table was generated on the 2017-03-18 when 1.0.4 was the latest LTS version available. (2.0 was released the day before)
| Distribution | Variant | Version Shipped | Known Issues |
| :----------- | :------ | :-------------- | :----------- |
|Fedora        |24 and 25| ​1.0             |missing critical updates|
|Ubuntu        |​Trusty aka 14.04| 0.12.3   |not a single fix applied in 3 years, dangerous|
|Ubuntu	       |Xenial aka 16.04| ​0.15.8   |16 months without any fixes, based on a dead branch|
|Debian        |​Jessie   |​0.14.10          |Awful: 2.5 years and 27 stable updates missing! Version no longer supported, includes known bugs, crashes and serious security vulnerabilities - dangerous!|
|Debian        |​Jessie-backports|0.17.6    |Backports an EOL version!?|
|Debian        |​Stretch  |0.17.6           |EOL version, known bugs and security vulnerabilities - do not use|
|Gentoo        |​Stable	​ |1.0.3	           |Not too bad: 1 minor update behind|
|Gentoo        |​Testing  |1.0.4            |Good: up to date!|
|​Arch          |n/a      |2.0              |Great: most up to date|
</details>

<details>
  <summary>0.14 comparison — December 2015</summary>

This table was last updated 2015-12-28, when 0.15.10 was the latest version available. (0.14.33 for LTS branch).
| Distribution | Variant | Version Shipped | Known Issues |
| :----------- | :------ | :-------------- | :----------- |
|Fedora        |21 and 22| ​0.15.9          | Up to date (0.15.10 in "testing" queue)|
|Ubuntu        |​Precise aka 12.04|0.0.7.36 |Far too many to list - not a single bug fix applied in 4 years!|
|Ubuntu        |​Trusty aka 13.04|0.12.3    |Far too many to list - not a single bug fix applied in 2 years, avoid|
|Ubuntu        |​Vivid aka 15.04|0.14.10    |Awful: 23 stable updates missing! version no longer supported, known bugs including crashes and vulnerabilities - avoid!|
|Debian        |​Squeeze Backports|0.3.11   |Fundamentally broken - do not use|
|Debian        |​Wheezy   |0.3.11           |Fundamentally broken - do not use|
|Debian        |​Wheezy-backports|0.14.10   |Awful: 23 stable updates missing! version no longer supported, known bugs including crashes and vulnerabilities - avoid!|
|Debian        |​Jessie   |0.14.10	   |Awful: 23 stable updates missing! version no longer supported, known bugs including crashes and vulnerabilities - avoid!|
|Debian        |​Jessie-backports|0.16.3    |Not too bad|
|Gentoo        |​Stable   |0.15.6           |Not too bad: 4 minor updates behind|
|Gentoo        |​Testing  |​0.15.9           |Good: only one minor update behind|
|​Arch          |n/a      |​0.15.9           |Good: only one minor update behind|
</details>

---

[← Wiki home](./Home) · [Download official packages](https://xpra-org.github.io/xpra/Download/Linux.html) · [Ubuntu package issues](./Distribution-Packages-Ubuntu)
