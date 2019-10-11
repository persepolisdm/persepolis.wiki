<div dir="rtl"> 

برای نصب پرسپولیس روی دبین و دبین بیس ها مثل کالی و دیپین میتوانید فایل deb را از لینک زیر دانلود کنید و خودتان نصب کنید

[لینک](http://github.com/persepolisdm/persepolis/releases)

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
W: GPG error: http://ppa.launchpad.net/persepolis/ppa/ubuntu xenial InRelease: 
The following signatures couldn't be verified because the public key is
 not available: NO_PUBKEY AC4E8D9CDCB0980D
```

<div dir="rtl"> 
اول از همه کلیدی که در پیعام خطا هست را کپی کنید . در مثال من کلید AC4E8D9CDCB0980D هست . 
این دستور را اجرا کنید

<div dir="ltr"> 


```
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys کلید-کپی-شده
```
<div dir="rtl"> 

که برای مثال بالا به این شکل است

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

<div dir="rtl"> 

### اگر شما کاربر دبین با اسم رمز باستر هستید، میتوانید پرسپولیس را از مخازن رسمی دبین نصب کنید ولی متاسفانه نسخه موجود در مخازن دبین بسیار قدیمی است.

<div dir="ltr"> 

```
sudo apt-get update && sudo apt-get install persepolis
```

