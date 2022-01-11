# VNC

[Virtual Network Computing
*(VNC)*](https://en.wikipedia.org/wiki/Virtual_Network_Computing) is a
generic graphical desktop-sharing protocol, using a client-server
model.

The protocol itself does not include encryption, so it is often
tunneled through **ssh**.

## Main links

* [TigerVNC](https://tigervnc.org/)
* [RealVNC client for Windows](https://www.realvnc.com/de/connect/download/viewer/)
* [Short how-to](https://blog.linuxfabrik.ch/2017/07/remote-access-und-desktop-sharing-mit-tigervnc/)
* [Gentoo docs for TigerVNC](https://wiki.gentoo.org/wiki/TigerVNC)
* [Arch docs for TigerVNC](https://wiki.archlinux.org/title/TigerVNC)

## Basic setup

[TigerVNC](https://tigervnc.org/), available on gentoo, supports
various use cases:
* a specific users logs in into the server and either
  - shares its session on a remote client
  - starts new sessions on remote clients
* the server supports remote sessions for multiple users

Windows binaries for TigerVNC are available on
[Sourceforge](https://sourceforge.net/projects/tigervnc/): simply
download and execute `vncviewer64-1.12.0.exe`.

### Users logs in and starts remote sessions

Create a password with
[`vncpasswd`](https://tigervnc.org/doc/vncpasswd.html).

Edit then `~/.vnc/xstartup` to configure the windows manager for the
VNC sessions; for instance use
```
#!/bin/sh

unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
i3 &
```

Finally, start the server with
[`vncserver`](https://tigervnc.org/doc/Xvnc.html):
```
vncserver :1
```

The client can now connect to this display: with 
[`vncviewer`](https://tigervnc.org/doc/vncviewer.html) using
```
vncviewer <server-ip>:1
```
or connecting to `<server-ip>:5901`.
 
#### Using ssh tunnels for encryption

A nice overview can be found [here](https://wiki.archlinux.org/title/TigerVNC#Accessing_vncserver_via_SSH_tunnels).

The main idea is to force TigerVNC to accept connections only from
`localhost`, using the
[`-localhost`](https://tigervnc.org/doc/Xvnc.html) option. The client
is then forced to build an ssh connection before reaching the server.

In Windows, RealVNC does not support ssh tunnels natively. A common
solution is using [`PuTTY`](https://www.chiark.greenend.org.uk/~sgtatham/putty/) to set up the tunnel before connecting to the
server, as expained for instance
[here](https://www.cs.uni-potsdam.de/ti/lehre/05-ALuP-I/anleitung_vncssh.html).

