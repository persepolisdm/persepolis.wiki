<div dir="rtl"> 

برای نصب پرسپولیس روی سیستم عامل دبین و دبین بیس ها مثل کالی و دیپین میتوانید بسته deb را از(اینجا دانلود کنید و خودتان نصب کنید
(link)[https://github.com/persepolisdm/persepolis/releases]

یا از مخازن لانچپد پرسپولیس استفاده نمایید. برای این کار این دستورات را در ترمینال وارد کتید و اینتر بزنید:


<div dir="ltr"> 

```
sudo echo "deb http://ppa.launchpad.net/persepolis/ppa/ubuntu xenial main #deb-src http://ppa.launchpad.net/persepolis/ppa/ubuntu xenial main " > /etc/apt/sources.list.d/persepolis-ppa.list
```


```
sudo apt-get update
```

<div dir="rtl"> 

اگر به خطای gpg نظیر این خطا برخورد کردید: 


<div dir="ltr"> 


```
W: GPG error: http://ppa.launchpad.net/persepolis/ppa/ubuntu xenial InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY AC4E8D9CDCB0980D
```

<div dir="rtl"> 

این دستور رو اجرا کنید

<div dir="ltr"> 


```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys AC4E8D9CDCB0980D
```

<div dir="rtl"> 

و درنهایت یا این دستور پرسپولیس را نصب کنید:

<div dir="ltr"> 

```
sudo apt-get update && sudo apt-get install persepolis
```
