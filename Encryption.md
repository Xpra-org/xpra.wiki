![Authentication](https://xpra.org/icons/authentication.png)

Access to Xpra's sessions over `TCP` and unix domain sockets (see [network](./Network)) can be protected using [authentication modules](./Authentication) but those do not protect the network connection itself from man in the middle attacks.

For that, you need to use one of these three options:
* [SSL](./SSL)
* [AES](./AES)
* [SSH](./SSH)