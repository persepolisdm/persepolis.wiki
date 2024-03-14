<div dir="rtl"> 

برای نصب پرسپولیس رو مک ابتدا وارد این [لینک](https://github.com/persepolisdm/persepolis/releases) شوید و بسته dmg را دانلود کنید و از حالت فشرده خارج کنید و بعد از خروج از حالت فشرده فایل  Persepolis Download Manager.app را حتما به پوشه Application در سیستم عامل خود انتقال دهید.

![](https://raw.githubusercontent.com/persepolisdm/persepolisdm.github.io/d47dca1e658b30bde31c3df3e3df46b6b9c1f3d5/img/screen/mac_can't_be_opened.png)

اگر در اجرای فایل با پیغام `"Persepolis Download Manager.app" is damaged and can't be opened. You should move it to the Trash` مواجه شدید می‌توانید از دستور زیر در ترمینال استفاده کنید و پس از اجرای دستور سیستم عامل خود را ریستارت کنید:

`sudo spctl --master-disable`

دستور بالا باعث می‌شود در تنظیمات در بخش حریم خصوصی جدا از نصب از اپ استور و توسعه دهندگان تایید شده توسط اپل بخش جدید با عنوان `Anywhere` اضافه شود.

![](https://raw.githubusercontent.com/persepolisdm/persepolisdm.github.io/c09560bc17433512e0b2cddab33c85cbd768cd67/img/screen/anywhere_security_mac.png)

با انتخاب گزینه نصب از هرمکانی پرسپولیس به درستی در سیستم عالم شما اجرا می‌شود و می توانید از آن استفاده کنید.

اگر کاربر [brew](https://brew.sh/) هستید میتواید پرسپولیس را با این دستور نصب کنید:

‍‍‍`brew install persepolis-download-manager`

پیش از نصب از بروز بودن brew اطمینان حاصل کنید.

در حالت معمول نیازی ندارید خودتان بسته نصب پرسپولیس را بسازید و میتوانید از راهنمایی که ذکر شد برای نصب استفاده کنید. ولی اگر خودتان به هر دلیلی دوست دارید  بسته نصب پرسپولیس را درست کنید این [راهنما](https://github.com/persepolisdm/mac-package-build) را مطالعه کنید.

