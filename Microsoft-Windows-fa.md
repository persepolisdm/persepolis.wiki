<div dir="rtl">

برای نصب پرسپولیس روی سیستم عامل ویندوز به این [لینک](http://github.com/persepolisdm/persepolis/releases) رفته و با توجه به اینکه از سیستم عامل ۳۲ بیتی استفاده میکنید یا ۶۴ بیتی، بسته ۳۲ بیتی یا ۶۴ بیتی با پسوند exe رو دانلود کنید.
اگر نمیدانید که از سیستم عامل ۳۲ بیتی استفاده میکنید یا ۶۴ بیتی ، کافی است برنامه Command Promt را در ویندوز اجرا کنید و این کد را وارد کنید و اینتر بزنید. خروجی این کد پاسخ شما خواهد بود:

<div dir="ltr">

```
wmic os get osarchitecture
```

<div dir="rtl">

بعد از دانلود بسته بر روی فایل exe دانلود شده دابل کلیک کنید تا اجرا شود. مراحل نصب را دنبال کنید.

بعد از پایان مراحل نصب روی آیکن پرسپولیس دابل کلیک کنید تا پرسپولیس اجرا شود . بعد از اولین اجرای پرسپولیس فایروال ویندوز به شما این اخطار را نشان میدهد


![ScreenShot](https://persepolisdm.github.io/img/screen/windows_firewall.jpg)

حتما باید بر روی allow access کلیک کنید.



در حالت معمول نیازی ندارید خودتان بسته نصب پرسپولیس را بسازید و میتوانید از راهنمایی که ذکر شد برای نصب استفاده کنید. ولی اگر خودتان به هر دلیلی دوست دارید  بسته نصب پرسپولیس را درست کنید این [راهنما](https://github.com/persepolisdm/persepolis-windows-package-build) را مطالعه کنید.


### راه‌های نصب غیر رسمی
بعضی از کاربران داوطلب، پرسپولیس را روی Scoop و AppGet و Chcolatey قرار دادند.
اگر چه اینکار از طرف تیم توسعه‌دهنده پرسپولیس انجام نشده 
ولی به پاس زحمتشان شیوه‌های نصب را در اینجا معرفی می‌کنیم 
و امیدواریم که برای کاربران مفید واقع شود.

اگر کاربر [Scoop](https://scoop.sh/) هستید:

<div dir="ltr">

```
scoop bucket add extras
scoop install persepolis

```

<div dir="rtl">

اگر کاربر [Chcolatey](https://chocolatey.org/packages/persepolis) هستید:


<div dir="ltr">

```
 choco install persepolis
```

<div dir="rtl">

اگر کاربر [AppGet](https://appget.net/packages/i/persepolis) هستید:


<div dir="ltr">

```
 appget install persepolis
```
