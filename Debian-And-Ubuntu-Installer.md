For installing on [Debian](https://debian.org) and [Ubuntu](https://ubuntu.com) you have two options:

* Install On Debian Based Distros:
 * Install from [source](https://github.com/persepolisdm/persepolis)
 * Install from [Launchpad](https://launchpad.net/persepolis)

### Installing from source:

use this command to install latest version of Persepolis from source:

    $ sudo apt-get install aria2 pulseaudio-utils libnotify-bin python3-pyqt5 libqt5svg5 python3-requests git && git clone https://github.com/persepolisdm/persepolis.git && cd persepolis && cd persepolis && ./install

###Installing from Launchpad:

for installing from Launchpad use below commands:

    $ sudo add-apt-repository ppa:persepolis/ppa
    $ sudo apt-get update
    $ sudo apt-get install persepolis