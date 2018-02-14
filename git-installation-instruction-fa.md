<div dir="rtl"> 

اگر از توزیع های معروفی مثل آرچ و فدورا و دبین و اوبونتو و اوپن سوزه استفاده میکنید ، توصیه میکنیم از شیوه های نصبی که در راهنما برای هر توزیع ذکر شده استفاده کنید.
با نصب پرسپولیس از روی کد سورس شما آخرین تغییرات روی گیت هاب را نصب میکنید که ممکن است پایدار نباشد و برای آزمایش است.


قبل از هر چیز از نصب بودن این بسته های پیش نیاز روی سیستم عامل خود مطمئن شوید.


`aria2` , `libnotify-bin` , `python 3` , `pyqt5` , `qt5-svg` , `python3-requests` , `python3-setproctitle` , `python3-setuptools` , `sound-theme-freedesktop` , `python3-psutil` , `youtube-dl`

در بعضی توزیع ها بسته `python3-pyqt5.qtsvg` هم باید نصب شود.

#### کد نصب پیش نیازها در آرچ لینوکس


<div dir="ltr">

```
    sudo pacman -S aria2 libnotify python-pyqt5 qt5-svg python-requests python-setproctitle python-setuptools sound-theme-freedesktop python-psutil youtube-dl
```

<div dir="rtl">

#### کد نصب پیش نیازها برای دبین و اوبونتو و ....


<div dir="ltr">

```
    sudo apt-get install aria2 sound-theme-freedesktop libnotify-bin python3-pyqt5 libqt5svg5 python3-requests python3-setproctitle python3-setuptools python3-psutil youtube-dl python3-pyqt5.qtsvg
```

<div dir="rtl">


#### کد نصب پیش نیازها در فدورا


<div dir="ltr">

```
    sudo dnf install aria2 sound-theme-freedesktop libnotify python3-qt5 qt5-qtsvg python3-requests python3-setproctitle python3-setuptools python3-psutil youtube-dl
```

<div dir="rtl">

### بعد از نصب پیش نیازها این کدها را اجرا کنید

<div dir="ltr">

```
    git clone "https://github.com/persepolisdm/persepolis.git" 
    cd persepolis
```

<div dir="rtl">

برای نصب:

<div dir="ltr">

```
    sudo python3 setup.py install
```

<div dir="rtl">

برای خارج کردن از نصب

<div dir="ltr">

```
    sudo python3 uninstall.py
```




