Pull requests are always welcome :) We love pull requests :)

1- Use "4 spaces" for tab, please.

2- Please create clear! pull requests.
Please add comments to your codes and ... :)

We prefer longer but  **MORE CLEAR** codes!

3- Try to use [PEP 8 style guide for python codes](https://www.python.org/dev/peps/pep-0008/).
Please checkout [.pep8 file](https://github.com/persepolisdm/persepolis/blob/master/.pep8).

We use [camelCase method](https://en.wikipedia.org/wiki/Camel_case) for naming functions and methods. 

4- Persepolis developers are linux users but we develope persepolis for BSD, Windows and Mac too.
So please make sure that your codes don't have any problem with other platforms.

you can specify a platform in your codes. see [this](https://github.com/persepolisdm/persepolis/blob/master/persepolis/scripts/browser_integration.py) for example.


5- We put all the codes that related to UI in [persepolis/gui](https://github.com/persepolisdm/persepolis/tree/master/persepolis/gui) folder and we put other codes in [persepolis/scripts](https://github.com/persepolisdm/persepolis/tree/master/persepolis/scripts) folder . 

## I want to edit UI
Please DON'T use QtDesigner for creating or modifing UIs for persepolis. code yourself! because QtDesigner creates some additional and unnecessary codes in python.


## I want to add some new icons to the Persepolis
1- Create a folder for your icons in [resources folder](https://github.com/persepolisdm/persepolis/tree/master/resources). You can find icons name from other icons folder.
Please create SVG icons.

2- After creating all of your icons, you must add your icons path to the [resources.qrc](https://github.com/persepolisdm/persepolis/blob/master/resources/resources.qrc) file. You can find example [here](https://github.com/persepolisdm/persepolis/blob/master/resources/resources.qrc).

3- Open your terminal, change directory with `cd` command to the icons folder, and run this command:
`bash resources_generator.sh -r`

4- Go to [persepolis/scripts](https://github.com/persepolisdm/persepolis/tree/master/persepolis/scripts) and edit [setting.py](https://github.com/persepolisdm/persepolis/blob/master/persepolis/scripts/setting.py) and add your icons name to the file(see iconSizeComboBoxChanged method). 

5- Run persepolis from test folder(see [this](How-can-I-test-persepolis-without-installation))

6- Select preferences from edit menu. select your icons and please test your icons in all sizes!(16, 24, 32, 48, 128)


## I want to add some new color schemes
1- See [persepolis/gui/palletes.py](https://github.com/persepolisdm/persepolis/blob/master/persepolis/gui/palettes.py) file.
You can also use [qss file](https://github.com/persepolisdm/persepolis/blob/master/resources/dark_style.qss).

2- Create separate class for you color scheme(If you don't want to use qss). If you are new you can copy/paste a class and edit that class :)

Read this to learn about [QPallete](http://pyqt.sourceforge.net/Docs/PyQt4/qpalette.html)
Read this to learn about [QSS files](http://doc.qt.io/qt-5/stylesheet-syntax.html)

3- Go to [persepolis/scripts/persepolis.py](https://github.com/persepolisdm/persepolis/blob/master/persepolis/scripts/persepolis.py) file.
See setPersepolisColorScheme method. add your color scheme to the method. Please pay attention to setStyleSheet :)

4- Go to [persepolis/scripts](https://github.com/persepolisdm/persepolis/tree/master/persepolis/scripts) and edit [setting.py](https://github.com/persepolisdm/persepolis/blob/master/persepolis/scripts/setting.py) and add your color scheme to the file(find "set color_scheme comment"). 

5- Run persepolis from test folder(see [this](How-can-I-test-persepolis-without-installation))

6- Select preferences from edit menu.Select Fusion style. Select your color scheme. Restart persepolis.

## I want to add new sites to "Video Finder"
Persepolis uses [yt-dlp](https://github.com/yt-dlp/yt-dlp) for finding media files. So video finder [supported sites](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md) is related to yt-dlp, not persepolis!
[Persepolis web extensions](https://github.com/persepolisdm/persepolis/wiki/Home-en#extensions) detects youtube links automatically and you can send them to persepolis's video finder with a simple write-click in your browser.
If you want add your favorite site, see "supported_sites_list" list in this [file](https://github.com/persepolisdm/persepolis/blob/master/persepolis/scripts/mainwindow.py). 

Good Luck!


