# بارگذاری اولیه NOVA برای آزمایش آپدیت خودکار

مخزن مقصد: https://github.com/taha1388hamreh-dot/NOVA-Desktop

این بسته شامل دو مورد است:

1. `NOVA_Updater_Test_Source.zip` — سورس نسخه پایه 1.0.1. فایل صوتی CHANMINA در آن تعبیه نشده؛ کتابخانه آپلود موسیقی شخصی فعال است.
2. `.github/workflows/release-windows.yml` — گردش‌کار ساخت و انتشار فایل Setup و metadata لازم برای electron-updater.

## روش با GitHub Desktop

1. در GitHub Desktop از File > Clone repository استفاده و مخزن `taha1388hamreh-dot/NOVA-Desktop` را Clone کنید.
2. محتویات این بسته را در پوشه محلی مخزن کپی کنید؛ مسیر `.github/workflows/release-windows.yml` را حفظ کنید.
3. Commit با پیام `Add NOVA updater test source` و سپس Push origin را بزنید.
4. در PowerShell داخل پوشه مخزن اجرا کنید:

```powershell
git tag v1.0.1
git push origin v1.0.1
```

5. در GitHub > Actions منتظر موفقیت `NOVA Windows Release` بمانید. در Releases باید نسخه `v1.0.1` به همراه `NOVA-Setup-1.0.1-x64.exe`, `latest.yml` و فایل `.blockmap` منتشر شود.
6. Setup نسخه 1.0.1 را یک بار دستی نصب کنید؛ نسخه 1.0.0 آپدیت‌گیر ندارد.
7. برای تست، بدون تغییر سورس یک تگ آزمایشی جدید بزنید:

```powershell
git tag v1.0.2
git push origin v1.0.2
```

گردش‌کار نسخه برنامه را از روی تگ می‌گیرد؛ بنابراین نسخه 1.0.2 ساخته و منتشر می‌شود. NOVA 1.0.1 را باز کنید؛ پس از حدود 10 ثانیه باید نسخه 1.0.2 را پیدا و دانلود کند. پس از پیام آماده‌شدن، Restart and Install را انتخاب کنید.

## نکات

- نسخه نصب‌شده باید Setup/NSIS باشد؛ Portable آپدیت خودکار ندارد.
- انتشار فقط با تگ‌های `vMAJOR.MINOR.PATCH` اجرا می‌شود.
- مخزن عمومی است؛ سورس عمومی شامل موسیقی دارای کپی‌رایت نیست.
- اولین نصب 1.0.1 دستی است. تست خودکار از 1.0.1 به 1.0.2 انجام می‌شود.
- حجم دانلود تفاضلی تضمین ثابت ندارد و به تفاوت فایل‌های بسته بستگی دارد.
