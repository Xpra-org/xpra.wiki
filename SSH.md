![SSH](https://xpra.org/icons/ssh.png)

This transport is supported by all python clients builds and most servers (but not MS Windows servers by default since those do not usually run an SSH server).

See also [network](./Network)


# OpenSSH
With Posix servers already running an SSH server, xpra sessions can be accessed without any extra configuration. ie:

    xpra attach ssh://USERNAME@HOST/DISPLAY

(the `DISPLAY` value may be omitted if the user only has a single active session)

Similarly, it is possible to start new sessions and connect to them in one command:

    xpra start ssh://USERNAME@HOST/ --start=xterm


The sessions do not require any specific `bind` command line options: the default xpra configuration will already create unix domain sockets which are forwarded to the client by the SSH transport. Those sockets can be seen with `xpra list` on the server.

# Builtin SSH
The server also supports the `bind-ssh` options which can be used to make the xpra server accept SSH connections on the addresses specified. ie:

    xpra start --bind-ssh=0.0.0.0:10000 --start=xterm

The client can then connect to this port using ssh:

    xpra attach ssh://HOST:10000/

This can be used to enable SSH connections to MS Windows servers. \
Regular TCP sockets can also be upgraded to SSH. For details, see [#1920](../../issues/1920).


# Client

The client can either use the builtin ssh client (based on [paramiko](http://www.paramiko.org/)), or an external tool. \
This can be configured using the `ssh` command line option. The default setting is `auto` which will use `paramiko` when it is present and fallback to the platform's default external tool when it is not.

On most platforms the default external tool is the `ssh` command, but on MS Windows it is `plink`.

## `ssh`
This mechanism relies on [openssh](https://www.openssh.com/) on Posix systems, optionally using [sshpass](https://sourceforge.net/projects/sshpass/) to supply passwords via the command line or connection files.

## `plink`
On MS Windows, the installer will bundle the [tortoisesvn](https://tortoisesvn.net/) version of [putty plink](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) which includes a GUI for host key confirmation and password input.

Since this mechanism relies on executing the ssh client program, you can use the same command line options as you normally would and / or use the openssh configuration files for using tunnels, restricting ciphers, etc.
ie: `--ssh="ssh -x -c blowfish-cbc"`

The `--exit-ssh` switch controls whether the SSH transport is killed when the client terminates, this can be useful if openssh is setup to use connection sharing. (see [#203](../../issues/203) for details)

## Paramiko

This backend is built into the client connection code and provides better diagnostics (using the `--debug=ssh` switch), and it provides a GUI for confirming host keys, entering key passphrases or passwords.
The downside is that since it does not use openssh at all, it does not have the same flexibility, it may require re-confirmation of known hosts and it may not support all the configuration options normally used with OpenSSH.