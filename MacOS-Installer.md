For installing Persepolis on MacOS [Download mac installation Package here](https://github.com/persepolisdm/persepolis/releases) and extract it; then move the `.app` file to `/Application` folder.

![](https://raw.githubusercontent.com/persepolisdm/persepolisdm.github.io/d47dca1e658b30bde31c3df3e3df46b6b9c1f3d5/img/screen/mac_can't_be_opened.png)

If you encounter message `"Persepolis Download Manager.app" is damaged and can't be opened. You should move it to the Trash` while running the file, you can use the following command in the terminal and restart your operating system after executing the command:

`sudo spctl --master-disable`

The above command causes a new section named `Anywhere' to be added in the settings in the privacy section apart from installing from the App Store and App Store and developers identified by Apple.

![](https://raw.githubusercontent.com/persepolisdm/persepolisdm.github.io/c09560bc17433512e0b2cddab33c85cbd768cd67/img/screen/anywhere_security_mac.png)

By selecting the installation option from anywhere, you can run Persepolis Download Manager correctly and use it.

If yo are [Brew](https://brew.sh/) user, you can install Persepolis with this command:

`brew install persepolis-download-manager`

Please update brew before installation.

If you want to build the package yourself, [Read This Document](https://github.com/persepolisdm/mac-package-build).
