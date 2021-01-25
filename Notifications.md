This feature allows server side applications to send system notifications (aka notifications bubbles) to the client.

It is supported on all platforms and controlled by the `notifications` [configuration option](./Configuration).

# Platform support
* MS Windows use system _bubbles_ - you may need to [configure your system](http://www.howtogeek.com/75510/beginner-how-to-customize-and-tweak-your-system-tray-icons-in-windows-7/) to show the xpra system tray icon and / or the bubbles
* MacOS clients use a custom GTK window since there was no system API until OSX 10.8.x (this should be replaced with native code at some point: [#1305](../issues/1305)
* posix clients can use `python-notify` or `python-dbus` (the exact name of the packages required vary)


# Debugging
* start both the client and server with the debug command line flags: `-d notify,dbus`
* you can also test notifications forwarding using the dbus interface or xpra control, ie: \
`xpra control :100 send-notification "hello" "world" "*"` \
will send the message to all clients.

# Screenshots
* MS Windows XP:
![MS Windows Notification](http://xpra.org/images/win2-notification.png)
* OSX 10.10.x client:
![MacOS Notification](http://xpra.org/images/osx-notification.png)
* Gnome-shell desktop:
![Gnome-Shell Notification](http://xpra.org/images/gnome-shell-notification.png)