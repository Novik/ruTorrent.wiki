# rtorrent install

## Quick installation

Since version 0.7.8 of [rtorrent](http://rakshasa.github.io/rtorrent), most distros have compiled [rtorrent](http://rakshasa.github.io/rtorrent) with [xmlrpc-c](http://xmlrpc-c.sourceforge.net/). If you are using a relatively current distro (e.g. Ubuntu 18.04LTS or newer) installation is as simple as using your package manager.
It's raccomanded to use the latest version of rTorrent, so you can check your distro version in this way:
    
    apt-get update
    apt-cache show rtorrent | grep Version

If this version suits good for you, you can install with:

    apt-get install rtorrent

Once installed you can proceed to [configure rtorrent](#rtorrent-setup-and-configuration)

## Long installation
If you want the latest version of rTorrent, you can compile it by yourself. Only advanced users should do this.

### Dependencies:
 * [gcc](http://gcc.gnu.org/)
 * [ncurses](http://www.gnu.org/software/ncurses/)
 * [libsigc++-2.0](http://libsigc.sourceforge.net/)
 * [libssl](http://www.openssl.org/)
 * [xmlrpc-c](http://xmlrpc-c.sourceforge.net/)
 
### Compile and install xmlrpc-c
It's recommended that you use a newer version of [xmlrpc-c](http://xmlrpc-c.sourceforge.net/).
We use the svn stable version in this guide.

```
svn co http://svn.code.sf.net/p/xmlrpc-c/code/stable xmlrpc-c
cd xmlrpc-c
./configure
make
make install
```

### Compile and install libtorrent

Now you can compile and install libtorrent as follows:

```
cd ~
wget http://rtorrent.net/downloads/libtorrent-0.13.8.tar.gz
tar -zxvf libtorrent-0.13.8.tar.gz
cd libtorrent-0.13.8
bash autogen.sh
./configure
make
make install
```
### Compile and install rTorrent

Now you can compile and install rTorrent as follows:

```
cd ~
wget http://rtorrent.net/downloads/rtorrent-0.9.8.tar.gz
tar -zxvf rtorrent-0.9.8.tar.gz
cd rtorrent-0.9.8
bash autogen.sh
./configure --with-xmlrpc-c
make
make install
```

On a [FreeBSD](http://www.freebsd.org/) system with [Ports](http://www.freebsd.org/ports/) installed, all of the above can be done with a single line of code:

```
cd /usr/ports/net-p2p/rtorrent/ && make install clean
```

## rtorrent Setup and Configuration

rTorrent can be run as any user (or multiple users).  Generally, it's a bad idea to run rtorrent as the root user, so create a unique user, and make sure to add a configuration file (.rtorrent.rc) in the home folder.
Make sure to enable scgi port with something like this:

```
scgi_port = 127.0.0.1:5000
```