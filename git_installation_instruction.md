If you are using ArchLinux base os or ubuntu base os or fedora base os or OpenSuse base os , we recommend to use persepolis repository.
You can find installation instructions in our [website](http://persepolisdm.github.io/) , beucause git version is on development and not stable . but if you want install persepolis from git for
any reason follow this instructions .

##Linux

### Before running install file make sure that all dependencies are installed on your system!
You must have `aria2` , `pulseaudio-utils` , `libnotify-bin` , `python 3` , `pyqt5` , `qt5-svg` , `python3-requests` , `python3-setproctitle`  installed.

#### Installing Dependencies for Archlinux

    $ sudo pacman -S aria2 vorbis-tools libnotify python-pyqt5 qt5-svg python-requests python-setproctitle

#### Installing Dependencies for Debian and Debian base distros (ubuntu, ... )

    $ sudo apt-get install aria2 pulseaudio-utils libnotify-bin python3-pyqt5 libqt5svg5 python3-requests python3-setproctitle

#### Installing Dependencies for Fedora

    $ sudo dnf install aria2 pulseaudio-utils libnotify python3-qt5 qt5-qtsvg python3-requests python3-setproctitle



### Installing Persepolis Download Manager itself

    $ git clone "https://github.com/persepolisdm/persepolis.git" 
    $ cd persepolis

to install

    $ bash install 

to uninstall,

    $ bash uninstall





