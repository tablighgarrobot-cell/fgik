# ربات بازار نقل‌وانتقالات فوتبال
همه فایل‌ها در یک پوشه و بدون زیرپوشه هستند.

## استقرار Render Web Service
Build command: `pip install -r requirements.txt`
Start command: `python main.py`
متغیرها: `BOT_TOKEN`، `OWNER_ID` (آیدی عددی مالک)، `CHANNEL_ID` (آیدی کانال؛ ربات باید ادمین باشد). برای حفظ SQLite در ری‌استارت، دیسک پایدار Render متصل کنید و `DB_PATH` را به مسیر آن تنظیم کنید.

## دستورات مالک
`/id`، `/addteam`، `/teams`، `/removeteam آیدی_مدیر`، `/deals`

ایموجی‌های سفارشی را با شناسه در `premium_emojis.json` قرار دهید. مبلغ فقط عدد است و ربات «کا» اضافه می‌کند.
