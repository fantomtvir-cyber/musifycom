MUSIFYCOM v7 | پنل آپلود آنلاین

این نسخه پنل انتخاب فایل و API آپلود را آماده کرده است. برای عملکرد آنلاین، یک‌بار باید Worker را به R2 متصل کنی.

راه‌اندازی یک‌باره Cloudflare:
1) یک R2 bucket با نام musifycom-media بساز.
2) در Worker فعلی musifycom از Settings > Bindings، یک R2 bucket binding اضافه کن: نام متغیر MEDIA و باکت musifycom-media.
3) در Settings > Variables and Secrets یک Secret با نام ADMIN_PASSWORD بساز و یک رمز قوی قرار بده.
4) Worker باید فایل _worker.js را به عنوان ورودی اجرا کند و binding فایل‌های استاتیک آن ASSETS باشد. تنظیمات نمونه در wrangler.json قرار دارد.
5) پس از Deploy، /admin.html را باز کن، رمز را وارد کن، فایل کاور و MP3 را انتخاب کن و ذخیره بزن.

سقف کاور ۸MB و سقف فایل صوتی ۱۰۰MB است. فقط فایل‌هایی را بارگذاری کن که حق انتشارشان را داری. رمز را داخل HTML یا JS قرار نده.

توجه: این ZIP آماده اتصال است، اما تا وقتی R2 binding و Secret در داشبورد تنظیم و Worker منتشر نشود، آپلود آنلاین فعال نخواهد شد.
