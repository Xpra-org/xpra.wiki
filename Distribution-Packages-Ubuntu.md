# Ubuntu Distribution Packages

> Why the Xpra packages supplied by Ubuntu have historically caused support,
> compatibility, and security problems.

> [!IMPORTANT]
> Install the [official Xpra packages](https://xpra-org.github.io/xpra/Download/Linux.html?method=deb) from `xpra.org`. This resolves
> the overwhelming majority of problems reported with Ubuntu's downstream
> packages.

The broader problems with [distribution packages](./Distribution-Packages) are
well documented. Ubuntu's packages have produced enough serious issues to merit
their own page.

## Reported problems

The following examples illustrate the range of failures associated with older
Ubuntu packages.

<details>
<summary>Show issue history</summary>

- [“stop” command kills the host X server](https://github.com/Xpra-org/xpra/issues/1032)
- [`/dev/tty0` errors due to prefix mangling](https://github.com/Xpra-org/xpra/issues/4090)
- [Unable to start Xpra remotely on Lubuntu 18.04](https://lists.devloop.org.uk/pipermail/shifter-users/2019-December/002450.html)
- [HTML5 client missing from Ubuntu packages](https://superuser.com/questions/1199110/),
  with [another example](https://github.com/mviereck/x11docker/issues/204#issuecomment-574943308)
- TTY permission issues with [Xdummy](https://github.com/Xpra-org/xpra/blob/master/docs/Usage/Xdummy.md)
- [Unable to start Xserver over SSH](https://bugs.launchpad.net/ubuntu/+source/xpra/+bug/1777753)
- [Ubuntu login screen hangs after installing Xpra](https://superuser.com/questions/1222706/ubuntu-login-screen-hangs-after-installing-xpra/1265430#1265430)
- [Unable to log in after installing Xpra on Ubuntu 16.04.2](https://askubuntu.com/questions/930161/)
- [Compatibility problems with Ubuntu 16.04's Xpra version](https://askubuntu.com/questions/821199/)
- [Clipboard failure](../issues/2580) with Ubuntu 18.04's `2.1.3-r17247`
- [Sudden failure on Ubuntu 18.04](https://github.com/kaueraal/run_scaled/issues/21#issuecomment-481983390)
- [Chrome windows cannot be resized or moved](https://lists.devloop.org.uk/pipermail/shifter-users/2020-May/002578.html)
- [Xdummy unavailable on Xenial](https://bugs.launchpad.net/ubuntu/+source/xserver-xorg-video-dummy/+bug/1589447/comments/8)
- [“Get started” example fails on Xubuntu 16.04](https://xpra.org/trac/ticket/1783#comment:5)
- [Workaround for a broken Debian/Ubuntu patch](../commit/d5dcf13a137ca9d58cf18d1479661b514f79aea8)
- [Packaging issue #2190](../issues/2190)
- [Proxy processes fail to close](https://github.com/Xpra-org/xpra/issues/3327#issuecomment-953431989)
- [Let's Encrypt certificates fail](https://github.com/Xpra-org/xpra/issues/3323#issuecomment-951587226)

</details>

<details>
<summary>Show historical support-chat examples</summary>

```text
18:39 < flonash> hi there! I'm trying to setup xpra in a ubuntu 16.04 docker container,
      but the "start-desktop" command isn't available back then. What alternatives are there? Thanks so much for helping me with this!
19:52 < flonash> it was still giving v0.15.6 ..
      but it looks like the instructions in that link weren't as helpful as
      https://winswitch.org/downloads/debian-repository.html?dist_select=xenial which worked
19:53 < flonash> I'm now up and running!

18:54 < caffeineaddict> damn, default ubuntu version is `xpra v2.1.3-r17247M` ...
      brb upgrading that first
19:31 < caffeineaddict> <.< latest version of software makes it work ... who'da thunk
```

</details>

## Use current commands

The example on Ubuntu's historical community page is outdated. Do not use:

```shell
xpra start :7; DISPLAY=:7 firefox
```

Use the current seamless-session command instead:

```shell
xpra seamless :7 --start=firefox
```

---

[← Wiki home](./Home) · [Download official packages](https://xpra-org.github.io/xpra/Download/Linux.html?method=deb) · [Distribution package guidance](./Distribution-Packages)
