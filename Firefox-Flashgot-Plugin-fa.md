<div dir="rtl"> 
دقت کنید که باید از جدیدترین نسخه پرسپولیس استفاده کنید!
از آنجایی که لیبره ولف یک نسخه شخصی‌سازه شده از فایرفاکس است، مراحل نصب افزونه با فایرفاکس مشترک است. فقط یک مرحله اضافه دارد.
برای اتصال پرسپولیس به فایرفاکس و لیبره ولف ، باید از لینک زیر افزونه پرسپولیس را در فایرفاکس  یا لیبره ولف نصب کنید. 
برای این کار وارد قسمت addons  شوید
و افزونه persepolis را جستجو کنید و نصب نمایید.

[link](https://addons.mozilla.org/en-US/firefox/addon/persepolis-dlm-integration/)


بعد از نصب افزونه پرسپولیس و مرورگر خود را ببندید و دوباره باز کنید.

## این مرحله فقط برای لیبره ولف نیاز است.
باید دو symlink ایجاد کنید. برای اطلاعات بیشتر این [لینک](https://librewolf.net/docs/faq/#how-do-i-get-native-messaging-to-work) را ببینید.

<div dir="ltr"> 

```

ln -s ~/.mozilla/native-messaging-hosts ~/.librewolf/native-messaging-hosts

sudo ln -s /usr/lib/mozilla/native-messaging-hosts /usr/lib/librewolf/native-messaging-hosts

```