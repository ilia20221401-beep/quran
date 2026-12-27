# Quran Karim — قرآن کریم

<div align="center">

**A complete, elegant Quran app for Android — built with Kotlin and Jetpack Compose.**

[![Android](https://img.shields.io/badge/Android-24%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![GitHub stars](https://img.shields.io/github/stars/ilia20221401-beep/quran?style=social)](https://github.com/ilia20221401-beep/quran/stargazers)

**زبان برنامه: فارسی** · **App language: Persian (فارسی)**

**[English](#english) · [فارسی](#فارسی) · [العربية](#العربية) · [اردو](#اردو) · [Türkçe](#türkçe) · [Indonesia](#indonesia)**

</div>

---

## English

### Why Quran Karim?

**The application interface and primary content language are Persian (فارسی).**

Quran Karim combines reading, listening, searching, reflection, and daily worship in one modern Android experience. Its complete Quran text is bundled in the app, so every Surah can be opened without an internet connection.

### Highlights

- **Complete Quran content** — all 114 Surahs and 6,236 verses, with Arabic Uthmani text and Persian translation
- **Powerful search** — find verses in Arabic, Persian, or by Surah name
- **Beautiful reading** — adjustable Arabic font size, auto-scaling, and Default, Night, and Sepia themes
- **Five renowned reciters** — Mishary Alafasy, Abdul Basit, Muhammad Siddiq Minshawi, Mahmoud Khalil Al-Husary, and Saad Al-Ghamdi
- **Offline audio** — stream or download Surah audio, with background caching and fallback sources
- **Audio controls** — play/pause, seeking, ±10 seconds, previous/next Surah, speed, repeat, and sleep timer
- **Verse-aware playback** — Quran.com timing data or estimated verse timing keeps audio aligned with the reader
- **Daily Ayah** — a changing daily verse paired with a short reflection
- **Bookmarks and notes** — save verses and attach personal notes
- **Surah and Ayah favorites** — filter, revisit, and organize frequently used passages
- **Tafsir** — dedicated commentary for selected verses and general contextual guidance for every verse
- **Prayer times** — NOAA-based astronomical calculations, countdown to the next prayer, and a Qibla bearing
- **Rabbana Duas** — selected Quranic supplications with Arabic text and Persian meaning
- **Digital tasbih** — daily and preset dhikr counters with configurable targets
- **Asma-ul-Husna** — all 99 names with Persian meanings and Quran references

### App experience

| Area | What it provides |
|---|---|
| Surahs | Browse all Surahs, filter by Juz 30, Meccan, Medinan, popular, or favorites |
| Reader | Arabic text, Persian translation, themes, font controls, audio sync, bookmarks, and notes |
| Search | Full bundled-corpus search, with a lightweight offline fallback |
| Favorites | Access saved Surahs and bookmarked Ayahs |
| Prayer & Qibla | Iranian city data, prayer schedule, next-prayer countdown, and bearing |
| Duas | Ayat-ul-Kursi and selected Rabbana prayers |
| Dhikr | Preset counters and completion targets |

### Technology

- **Language:** Kotlin
- **UI:** Jetpack Compose, Material 3
- **Architecture:** MVVM with Android `ViewModel`
- **Async:** Kotlin Coroutines and Flow/StateFlow
- **Networking:** Retrofit, OkHttp, Moshi
- **Media:** Android `MediaPlayer`
- **Storage:** SharedPreferences, app-private audio cache
- **Min SDK:** 24 (Android 7.0)
- **Target SDK:** 36
- **Build:** Gradle Kotlin DSL, Gradle 9.3.1

### Project structure

```text
app/src/main/
├── assets/quran/              # 114 offline Surah JSON files
├── java/com/example/
│   ├── audio/                 # playback, caching, repeat, and sleep timer
│   ├── data/model/            # Surahs, verses, search, duas, prayer, and dhikr data
│   ├── data/remote/           # Quran API and verse-timing repository
│   ├── ui/components/         # reusable Compose components
│   ├── ui/screens/            # Surah, reader, favorites, prayer, and other screens
│   └── ui/viewmodel/          # application state and navigation
└── res/                       # Android resources and app launcher icons
```

### Getting started

**Requirements**

- Android Studio with SDK 36
- JDK 17 or the JDK configured by your Android Studio installation
- Android device or emulator on API 24+

**Run locally**

```bash
git clone https://github.com/ilia20221401-beep/quran.git
cd quran
./gradlew assembleDebug
```

Open the project in Android Studio and run the `app` configuration, or install the debug APK:

```bash
./gradlew installDebug
```

The app uses bundled Quran assets and can operate offline for reading. Recitation streaming, downloads, and network verse lookup require internet access.

### Configuration

The project includes `.env.example` for optional secrets managed by the Android Secrets Gradle Plugin.

```properties
# .env
GEMINI_API_KEY=your_key_here
```

Keep real secrets out of source control. The placeholder `.env.example` file is not required for a normal debug build.

For a signed release, set the environment variables used in `app/build.gradle.kts`:

```bash
export KEYSTORE_PATH=/absolute/path/to/my-upload-key.jks
export STORE_PASSWORD='...'
export KEY_PASSWORD='...'
./gradlew assembleRelease
```

Add a Firebase `google-services.json` if you enable the Firebase services included in the project.

### Testing

```bash
./gradlew test
./gradlew connectedAndroidTest
```

### Contributing

Contributions are welcome:

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-improvement`
3. Keep changes focused and Kotlin-idiomatic.
4. Run tests and verify on an RTL Android device or emulator.
5. Open a pull request with a clear description and screenshots when UI changes are involved.

### Star the project

If Quran Karim is useful, **please give it a star** — it helps the project reach more people.

### Sources and attribution

- Quran text and Persian translation are obtained from bundled project assets and the [AlQuran Cloud API](https://alquran.cloud/api)
- Verse timing data uses [Quran.com](https://quran.com)
- Recitation sources include mp3quran.net and QuranicAudio
- Prayer calculations follow the project’s NOAA-based astronomical implementation

---

## فارسی

**زبان رابط کاربری برنامه فارسی است.**

قرآن کریم یک اپلیکیشن مدرن اندروید برای خواندن، شنیدن، جست‌وجو و تدبر در قرآن است که با **Kotlin** و **Jetpack Compose** ساخته شده است.

### امکانات

- متن کامل ۱۱۴ سوره و ۶۲۳۶ آیه همراه با ترجمه فارسی
- جستجوی عربی، فارسی و نام سوره‌ها
- خواندن آفلاین، حفظ مکان، علامت‌گذاری و یادداشت آیه
- پخش تلاوت از ۵ قاری، دانلود و پخش آفلاین، تکرار، سرعت و تایمر خواب
- هماهنگ‌سازی متن با زمان تلاوت
- آیه روز، تفسیر، دعای قرآنی، اذکار، اسماء الحسنی و اوقات شرعی
- حالت شب، کاغذ کاهی، تغییر سایز فونت و پشتیبانی کامل RTL

### اجرا

```bash
git clone https://github.com/ilia20221401-beep/quran.git
cd quran
./gradlew assembleDebug
```

حداقل اندروید مورد نیاز: **Android 7.0 / API 24**

---

## العربية

**لغة واجهة التطبيق هي الفارسية.**

قرآن كريم تطبيق أندرويد حديث وعملي للقراءة والاستماع والبحث والتأمل في القرآن الكريم، مبني باستخدام **Kotlin** و**Jetpack Compose**.

### المميزات

- جميع سور القرآن الـ114 وآياته الـ6236، مع ترجمة فارسية
- قراءة النصوص العربية والعمل دون اتصال بعد توفر الأصول ضمن التطبيق
- البحث بالعربية والفارسية وباسم السورة
- مئات الملاحظات والإشارات المرجعية وحفظ آخر موضع قراءة
- الاستماع إلى قراء معروفين مع التخزين المؤقت وتشغيل الصوت دون اتصال
- التفسير والأدعية الرقمية وأذكار السبحة وأوقات الصلاة واتجاه القبلة
- واجهة RTL ودعم الوضع الليلي وقرطاسية Sepia

### التشغيل

```bash
git clone https://github.com/ilia20221401-beep/quran.git
cd quran
./gradlew assembleDebug
```

الحد الأدنى: **Android 7.0 / API 24**

---

## اردو

**ایپ کی انٹرفیس زبان فارسی ہے۔**

قرآن کریم ایک جدید اینڈرائیڈ ایپ ہے جو **Kotlin** اور **Jetpack Compose** میں تعمیر کی گئی ہے۔ اس میں پڑھائی، تلاوت، تلاش، ترجیحی آیات، تفسیر اور روزانہ اذکار شامل ہیں۔

### اہم خصوصیات

- قرآن کی تمام 114 سورتیں اور 6236 آیتیں
- عربی متن اور فارسی ترجمہ
- آف لائن پڑھائی اور آڈیو کیش
- پانچ مشہور قراء، آواز کی رفتار، دہرانا، سلیپ ٹائمر اور پلے بیک کنٹرول
- آسانی سے تلاش، بک مارکس، ذاتی نوٹس اور روزانہ آیت
- نماز کے اوقات، قبلہ سمت، دعائیں اور 99 نام حسنٰی

### شروع کریں

```bash
git clone https://github.com/ilia20221401-beep/quran.git
cd quran
./gradlew assembleDebug
```

کم از کم Android 7.0 درکار ہے۔

---

## Türkçe

**Uygulamanın arayüz dili Farsçadır.**

Quran Karim, **Kotlin** ve **Jetpack Compose** ile geliştirilmiş modern bir Android Kur'an uygulamasıdır.

### Öne çıkanlar

- 114 sure ve 6.236 ayet
- Arapça metin ve Farsça çeviri
- Tamamen çevrimdışı okuma desteği
- Beş farklı kıraatçi ve çevrimdışı ses önbelleği
- Arama, ayet yer imi, kişisel notlar ve günlük ayet
- Tefsir, dua, dijital tesbih, namaz vakitleri ve kıble yönü
- RTL, gece ve sepya okuma temaları

### Çalıştırma

```bash
git clone https://github.com/ilia20221401-beep/quran.git
cd quran
./gradlew assembleDebug
```

Minimum sürüm: **Android 7.0 / API 24**

---

## Indonesia

**Bahasa antarmuka aplikasi ini adalah bahasa Persia.**

Quran Karim adalah aplikasi Android modern untuk membaca, mendengarkan, mencari, dan merenungkan Al-Qur'an. Aplikasi dibangun dengan **Kotlin** dan **Jetpack Compose**.

### Fitur utama

- 114 surah lengkap dan 6.236 ayat
- Teks Arab dan terjemahan Persia
- Pembacaan offline, pencarian, penanda ayat, dan catatan pribadi
- Lima qari ternama dengan cache audio offline
- Kontrol pemutaran, pengulangan, kecepatan, dan pengatur waktu tidur
- Ayat harian, tafsir, doa Quran, tasbih digital, waktu salat, dan arah kiblat
- Tema gelap, sepia, RTL, dan ukuran huruf yang dapat disesuaikan

### Menjalankan aplikasi

```bash
git clone https://github.com/ilia20221401-beep/quran.git
cd quran
./gradlew assembleDebug
```

Versi minimum: **Android 7.0 / API 24**

---

<div align="center">

**If this project helped you, give it a star ⭐**

Built with care for the Quran community.

</div>
