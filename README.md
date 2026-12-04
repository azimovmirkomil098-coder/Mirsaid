# Anime World Telegram Bot

## Render deploy
- Service type: **Background Worker** (bot polling uchun Web Service emas)
- Runtime: Python
- Build command: `pip install -r requirements.txt`
- Start command: `python main.py`
- Python: 3.11 yoki yangiroq
- Persistent Disk: mount path `/var/data` (SQLite bazasi saqlanishi uchun)

## Environment Variables
- `BOT_TOKEN` — BotFather tokeni
- `OWNER_ID` — sizning Telegram ID raqamingiz
- `TIMEZONE` — `Asia/Tashkent`
- `DB_PATH` — `/var/data/anime_world.db`

## Ishga tushirish
1. ZIP fayldagi papka ichidagi fayllarni GitHub repository root'iga yuklang.
2. Render'da Background Worker yarating yoki render.yaml orqali deploy qiling.
3. Environment Variables kiriting.
4. Persistent Disk ulang: `/var/data`.
5. Botga `/start`, admin panel uchun `/admin` yuboring.

## Eslatma
- Majburiy kanal tekshiruvi uchun botni kanalga admin qiling.
- Post yuborish uchun botni post kanaliga admin qiling.
- Majburiy kanalni `@username` yoki `-100...` ID ko‘rinishida kiriting.
- Rejali post intervali daqiqalarda; `0` — bir martalik.
- `❌ Bekor qilish` joriy FSM jarayonini to‘xtatadi.
- Bot polling rejimida ishlaydi; Render Background Worker kerak.
