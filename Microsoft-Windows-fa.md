<div dir="rtl">

بسته با فرمت exe را از [صفحه انتشار](http://github.com/persepolisdm/persepolis/releases) دانلود فرمایید.فقط نسخه ۶۴ بیتی موجود است.
بعد از دانلود بسته، بر روی فایل exe دانلود شده دابل کلیک کنید تا اجرا شود. مراحل نصب را دنبال کنید.

بعد از پایان مراحل نصب روی آیکن پرسپولیس دابل کلیک کنید تا پرسپولیس اجرا شود . بعد از اولین اجرای پرسپولیس فایروال ویندوز به شما این اخطار را نشان میدهد


![ScreenShot](https://persepolisdm.github.io/img/screen/windows_firewall.jpg)

حتما باید بر روی allow access کلیک کنید.

### Winget
پرسپولیس در [Winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/) هم موجود است. برای نصب پرسپولیس این دستور را اجرا کنید:

`winget install PersepolisDownloadManager.Persepolis`

برای بروزرسانی:

`winget upgrade PersepolisDownloadManager.Persepolis
`

### خودتان بیلد کنید!
در حالت معمول نیازی ندارید خودتان بسته نصب پرسپولیس را بسازید و میتوانید از راهنمایی که ذکر شد برای نصب استفاده کنید. ولی اگر خودتان به هر دلیلی دوست دارید  بسته نصب پرسپولیس را درست کنید این [راهنما](https://github.com/persepolisdm/persepolis-windows-package-build) را مطالعه کنید.


### راه‌های نصب غیر رسمی
بعضی از کاربران داوطلب، پرسپولیس را روی Scoop  قرار دادند.
اگر چه اینکار از طرف تیم توسعه‌دهنده پرسپولیس انجام نشده 
ولی به پاس زحمتشان شیوه‌های نصب را در اینجا معرفی می‌کنیم 
و امیدواریم که برای کاربران مفید واقع شود.

اگر کاربر [Scoop](https://scoop.sh/) هستید:

<div dir="ltr">

```
scoop bucket add extras
scoop install persepolis

```
