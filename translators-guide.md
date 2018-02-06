# Translators guide



If you are interested to translate Perseplis Download Manager to your language, here's a quick guide how to add a new language/update existing translations.

### Step 1: what do you need to start translating Persepolis Download Manager to your language?

In general, to start translating Persepolis Download Manager, you need to install these packages on your machine:

- pylupdate5
- Qt Linguist
- lupdate5 (optional, if you are more comfortable with working in CLI and you don't want to use "release" button in Qt lingust)
- and of course, Persepolis source code
#### if you are running windows:

everything you have to do is to install [pyqt5](http://pyqt.sourceforge.net/Docs/PyQt5/installation.html) and [Qt Linguist](https://github.com/thurask/Qt-Linguist/releases) packages


#### if you are running a linux distro:

<b>pylupdate5</b> and <b>Qt Linguist</b> may be distributed in different packages in different distros. you may for look them in your package manager.

For example, in arch linux, you can find <b>pylupdate5</b> and <b>Qt Linguist</b> in the following packages:

- [python-pyqt5](https://www.archlinux.org/packages/extra/x86_64/python-pyqt5/)
- [qt5-tools](https://www.archlinux.org/packages/extra/x86_64/qt5-tools/)

### step 2: Create new language/update existing language

Go to <b>resources</b> folder in Persepolis source code directory. open <b>translation_gen.py</b> with your favourite editor (Notepad++ is a good one if you are using Windows). then look for the line that starts with `TRANSLATIONS`. add `\` to the last line, and add `locales\ui_LOCALE_CODE.ts` to this file. (replace LOCALE_CODE with your locale code. you can find list of locales [here](https://gcc.gnu.org/onlinedocs/libstdc++/manual/localization.html#locale.impl.c))

for example, I want to add Spanish language. this is how my translation_gen.py `TRANSLATIONS` section should look like:

```
TRANSLATIONS += locales/ui_fa_IR.ts \
                locales/ui_es_ES.ts
```

save the changes. open a terminal in <b>resources</b> folder, then run:
```python3 translation_gen.py```

if everything goes well, you should get no error or warning in the output. then, you'll find a new file with .ts extension in <b>resources/locales/</b> path (this new file will be ui_es_ES.ts in this example)

<b>Note: if your language translation file(s) exist, and if you want to update existing file, just run ```python3 translation_gen.py```. this command will work for creating new translations files and updating existing language files. </b>

now open that newly created file with Qt linguist. select your country and your language. for example for Spanish:
 
![alt text](http://s8.picofile.com/file/8318701742/select.PNG)


now you can find phrases for translating here. if you click on each option in contexts section, you can see list of phrases for translation there.

![alt text](http://s8.picofile.com/file/8318702342/translate.PNG)

put translations for each phrase in Translation text box. when you've done, save the file.



When you've done, you may start a pull request to add your language to Persepolis project
