# علوم تشریح گوارش | Gastrointestinal Anatomy

پورتال آموزشی دوزبانهٔ علوم تشریح گوارش — گروه علوم تشریح، دانشگاه علوم پزشکی سمنان
مدرس: دکتر مهسا یعقوبی‌نژاد (Dr. Mahsa Yaghoubinejad)
نویسندگان: شایان زحمت‌کش، ابوالفضل جعفری، کیانا غلامعلی‌زاده، مهلا معتمدی، شهرزاد شریفی‌نژاد، امیررضا عبدالمحمدی
Authors: Shayan Zahmatkesh, Abolfazl Jafari, Kiana Gholamalizadeh, Mahla Motamedi, Shahrzad Sharifinejad, Amirreza Abdolmohammadi

۸ مبحث، ۶۸ بخش، ۳۹۹ شکل، ۳۷۲ سؤال (۱۹۱ علوم پایه + ۱۲۱ تألیفی + ۶۰ نمونه سؤالات چوراسیا)، خلاصهٔ شب‌امتحانی، مایندمپ و ویدیوهای آموزشی.

## امکانات
- اتاق بازی (`games.html`): شطرنج، تخته نرد، منچ و مار و پله — با کامپیوتر یا چندنفره، بدون اینترنت. مجوز کتابخانه‌های شطرنج در `games/licenses/` است.
- فلش‌کارت (`flashcards.html`): ۳۰۷ کارت از نکات خلاصهٔ شب‌امتحانی هر هشت مبحث.
- اندازهٔ قلم سایت‌گسترده (A−/A+) با ذخیرهٔ انتخاب کاربر؛ فونت وزیرمتن به‌صورت محلی در `assets/fonts/`.
- PDFهای فارسی در `exports/`: جزوهٔ کامل، بانک سؤالات با پاسخنامهٔ تشریحی و هشت جزوهٔ مبحثی (A4 عمودی، فهرست و بوکمارک کلیک‌پذیر).
- دکمهٔ «🖨️ چاپ / PDF» برای هر مبحث: روی کارت مبحث در صفحهٔ اصلی، در دسترسی سریع بالای هر مبحث و در فهرست مطالب کناری — دانلود مستقیم جزوهٔ فارسی همان مبحث (`exports/gi-anatomy-ch01.pdf` تا `ch08.pdf`).
- نسخهٔ آفلاین (ZIP): از [GitHub Releases](https://github.com/shayanzahmatkesh/gi-anatomy/releases/latest) دانلود کنید، از حالت فشرده خارج کنید و `index.html` را باز کنید.

## English

A bilingual (Persian / English) interactive study portal for gastrointestinal anatomy, Department of Anatomy, Semnan University of Medical Sciences.

**Instructor:** Dr. Mahsa Yaghoubinejad
**Authors:** Shayan Zahmatkesh, Abolfazl Jafari, Kiana Gholamalizadeh, Mahla Motamedi, Shahrzad Sharifinejad, Amirreza Abdolmohammadi

**Contents:** 8 modules, 68 sections, 399 figures, and 372 MCQs (191 basic-science exam questions, 121 authored questions, and 60 sample questions from Chaurasia), each with a descriptive answer key — plus exam-night summaries, interactive mindmaps, flashcards, a games room, and class videos linked directly to Telegram.

### Features
- **Per-module print PDFs:** every module card on the home page, the quick-access card at the top of each module, and the sidebar contents all carry a «🖨️ Print / PDF» button that downloads that module's Persian handout (`exports/gi-anatomy-ch01.pdf` … `exports/gi-anatomy-ch08.pdf`, print-ready A4 with clickable contents and bookmarks).
- **Full downloads on the home page:** the complete Persian handout (`exports/gi-anatomy-handout-fa.pdf`) and the question bank with descriptive answer keys (`exports/gi-anatomy-question-bank-fa.pdf`).
- **Offline version:** download the ZIP from [GitHub Releases](https://github.com/shayanzahmatkesh/gi-anatomy/releases/latest), unzip it, and open `index.html` — no server or build step needed.
- **Flashcards** (`flashcards.html`), **games room** (`games.html`: chess, backgammon, ludo, snakes & ladders), annotation tool, site-wide font scaling (A−/A+) with the choice saved in the browser, and the self-hosted Vazirmatn font (`assets/fonts/`).
- Persian, English, and side-by-side bilingual reading modes; light/dark themes; full-text search.

### Repository layout
```
index.html      Portal home + module reader (hash routing, #mod1 … #mod8)
flashcards.html Flashcard studio
mindmap.html    Interactive module mindmaps
games.html      Games room (games/ holds the four games)
css/            Styles, font scaling, snow, annotation
js/app.js       Reader engine: routing, search, quiz, videos, lightbox
js/modules/     Module data (mod01.js … mod08.js) + catalog
figures/        Module figures
exports/        Printable PDFs: complete handout, question bank, ch01–ch08
```
