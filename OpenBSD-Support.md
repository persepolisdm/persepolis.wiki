# Installing Persepolis on [OpenBSD](https://www.openbsd.org/)
## Install dependencies
To install Persepolis on OpenBSD you need to install following packages first:
* aria2
  * To install the port: `cd /usr/ports/www/aria2/ && make install clean`
  * To add the package: `doas pkg_add aria2`

* libnotify
  * To install the port: `cd /usr/ports/devel/libnotify/ && make install clean`
  * To add the package: `doas pkg_add libnotify`
* qtsvg
  * To install the port: `cd /usr/ports/x11/qt5/qtsvg/ && make install clean`
  * To add the package: `doas pkg_add qtsvg`
* python3
  * To install the port: `cd /usr/ports/lang/python/ && make install clean`
  * To add the package: `doas pkg_add python`
* py3-qt5
  * To install the port: `cd /usr/ports/x11/py3-qt5/ && make install clean`
  * To add the package: `doas pkg_add py3-qt5`
* py3-requests
  * To install the port: `cd /usr/ports/www/py3-requests/ && make install clean`
  * To add the package: `doas pkg_add py3-requests`
* py3-setproctitle
  * To install the port: `cd /usr/ports/devel/py3-setproctitle/ && make install clean`
  * To add the package: `doas pkg_add py3-setproctitle`
* pulseaudio (optional dependency for playing sound notifications)
  * To install the port: `cd /usr/ports/audio/pulseaudio/ && make install clean`
  * To add the package: `doas pkg_add pulseaudio`

You can install them using `pkg_add` or Ports.

## Install Persepolis
You can either download latest Persepolis [release](https://github.com/persepolisdm/persepolis/releases) or clone [persepolis](https://github.com/persepolisdm/persepolis) with git for installing Persepolis.
To clone persepolis repo you need to install git as follow: 
* To install the port: `cd /usr/ports/devel/git/ && make install clean`
* To add the package: `doas pkg_add git`   

After that go to persepolis directory and run following command as **`root`**:  
`sh ./install_openbsd`
