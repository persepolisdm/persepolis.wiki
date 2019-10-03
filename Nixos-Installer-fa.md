<div dir="rtl">
به دو شکل مختلف میتوان پرسپولیس را روی این توزیع نصب کرد:

1. روش امری
<div dir="ltr">
  
`nix-env install nixpkgs.persepolis`

<div dir="rtl">
2. روش اعلانی
  
کافی ست persepolis را به فایل configuration.nix اضافه کنید:
<div dir="ltr">
  
```
environment.systemPackages = with pkgs; [
  persepolis
  ...
 ]

```

<div dir="ltr">
  
`sudo nixos-rebuild switch --upgrade`

<div dir="rtl">

[آدرس صفحه مسئول بسته نیکس.او.اس در گیت هاب](https://github.com/LinArcX)
