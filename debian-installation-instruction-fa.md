<div dir="rtl"> 
اگر از دبین bookworm یا نسخه‌های قدیمی‌تر دبین استفاده می‌کنید، یا باید از باندل لینوکسی پرسپولیس استفاده کنید یا پرسپولیس را خودتان از سورس نصب کنید.
<div dir="rtl">
    <a href="https://github.com/persepolisdm/persepolis/wiki/Linux-bundle-fa">چگونه باندل لینوکسی پرسپولیس را نصب کنیم؟</a>
</div>
<div dir="rtl">
    <a href="https://github.com/persepolisdm/persepolis/wiki/git-installation-instruction-fa">چگونه پرسپولیس را از سورس نصب کنیم؟</a>
</div>

اگر از دبین trixie یا نسخه‌های جدید‌تر دبین استفاده می‌کنید، می‌توانید فایل .deb پرسپولیس را از صفحه انتشار دانلود کنید و خودتان نصب کنید.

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

### پرسپولیس در مخازن رسمی دبین هم موجود است.

<div dir="ltr"> 

```
sudo apt-get update && sudo apt-get install persepolis
```

