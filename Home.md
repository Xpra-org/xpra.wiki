Xpra started as _"screen for X"_ as its [seamless mode](./Seamless) allows you to run X11 programs, usually on a remote host, direct their display to your local machine, and then to disconnect from these programs and reconnect from the same or another machine(s), without losing any state.
It gives you remote access to individual graphical applications.  
Xpra is _open-source_ ([GPLv2+](../../COPYING)) with clients available for [many supported platforms](./Platforms) and the server includes a built-in [HTML5 client](https://github.com/Xpra-org/xpra-html5).  
Xpra can also be used to [access existing desktops](./Shadow-Server) or start remote [desktop sessions](./Start-Desktop).  
Xpra is usable over a variety of [network protocols](./Network) and does its best to adapt to the any network conditions.

# Key Features
Xpra forwards and synchronizes many extra desktop features which allows remote applications to integrate transparently into the client's desktop environment: [audio input and output](./Audio), [printers](./Printing), [clipboard](./Clipboard), [system trays](./System-Tray), [notifications](./Notifications),  [drag and drop](./DragAndDrop), [webcams](./Webcam), etc

It can also [open documents and URLs remotely](./File-Transfers), display [high bit depth content](./Image-Depth) and it will honour the [display's DPI](./DPI).

# Network Access
Xpra servers can support [many different types of connections](./Network) using a single TCP port: [SSL](./SSL), [SSH](./SSH), (secure) http / websockets, RFB, etc..\
Connections can be secured using [encryption](./Encryption) and [many authentication modules](./Authentication).\
Sessions can be automatically announced on LANs using [multicast DNS](./Multicast-DNS) so that clients can connect more easily using a GUI (run `xpra mdns-gui`).\
Its flexible [proxy server](./Proxy-Server) can be used as a front end for multiple server sessions.

# Getting Started
Either [download the official packages](./Download) or [install from source](./Building) (usually just `python3 ./setup.py install`).

Then you can just run:
```
xpra start ssh://USER@HOST/ --start=xterm
```
To start `xterm` on `HOST` and display it locally (`xterm` must be installed on `HOST`).  
For more examples, see [usage](./Usage).
