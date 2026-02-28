# 🎤 Ovozli Xabarni Matnga O'giruvchi Bot

## 📁 Fayl tuzilmasi
```
├── main.py          ← Asosiy bot (handler'lar)
├── transcriber.py   ← Audio → Matn (Whisper + Google STT)
├── storage.py       ← SQLite database (sozlamalar, statistika)
├── keyboards.py     ← Inline klaviaturalar
├── config.py        ← Sozlamalar
├── utils.py         ← Yordamchi funksiyalar
├── requirements.txt ← Kutubxonalar
└── .env             ← BOT_TOKEN (bu faylni hech kimga bermang!)
```

---

## ⚙️ O'rnatish

### 1. ffmpeg o'rnatish (MUHIM!)
**Windows:**
1. https://www.gyan.dev/ffmpeg/builds/ dan `ffmpeg-release-essentials.zip` yuklab oling
2. `C:\ffmpeg` papkasiga oching
3. System PATH ga `C:\ffmpeg\bin` qo'shing
4. CMD da tekshiring: `ffmpeg -version`

### 2. Python kutubxonalarini o'rnatish
```bash
pip install -r requirements.txt
```

### 3. Whisper o'rnatish (agar kerak bo'lsa)
```bash
pip install openai-whisper
```
> ⚠️ Birinchi ishga tushganda Whisper modeli internetdan yuklanadi (100MB-1GB)

### 4. .env fayl yaratish
```
BOT_TOKEN=bu_yerga_tokeningizni_yozing
WHISPER_MODEL=base
```

### 5. Botni ishga tushirish
```bash
python main.py
```

---

## 🤖 Whisper modellari

| Model  | Hajm   | Tezlik | Sifat     | Tavsiya |
|--------|--------|--------|-----------|---------|
| tiny   | 39 MB  | ⚡⚡⚡   | ⭐⭐       |         |
| base   | 74 MB  | ⚡⚡    | ⭐⭐⭐      | ✅       |
| small  | 244 MB | ⚡     | ⭐⭐⭐⭐    |         |
| medium | 769 MB | 🐢     | ⭐⭐⭐⭐⭐  |         |

`.env` da `WHISPER_MODEL=base` → yaxshi balans.

---

## 🔒 Xavfsizlik

- `.env` faylini **hech kimga bermang**
- `.env` ni `.gitignore` ga qo'shing
- Tokenni boshqalar ko'rgan bo'lsa, @BotFather dan yangi oling

---

## 📊 Buyruqlar

| Buyruq       | Vazifasi                    |
|--------------|-----------------------------|
| `/start`     | Botni ishga tushirish       |
| `/help`      | Yordam                      |
| `/settings`  | Sozlamalar (til, guruh)     |
| `/stats`     | Statistika                  |
