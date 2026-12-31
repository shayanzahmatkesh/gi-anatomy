# Gastrointestinal Anatomy

A bilingual (Persian/English) study portal for the anatomy, histology, and embryology of the digestive system, following the lectures of **Dr. Yaghoubinejad**, Department of Anatomical Sciences, School of Medicine, Semnan University of Medical Sciences (SEMUMS).

**Live site:** https://shayanzahmatkesh.github.io/gi-anatomy/

**Offline copy:** download the repository as a ZIP from GitHub (Code → Download ZIP), unzip it, and open `index.html` — or serve the folder locally (below). Flashcards, games, and the PDFs work without a connection; the class videos are linked from each session cover.

## What's inside

1. Oral Cavity, Pharynx and Oesophagus
2. Abdominal Wall and Peritoneum
3. Stomach
4. Small and Large Intestine
5. Liver and Biliary Tract
6. Pancreas and Spleen
7. Histology of the Digestive System
8. Embryology of the Digestive System

Across the 8 modules: **68 sections, 399 captioned figures, and 372 questions** with descriptive answer keys, an exam-eve summary at the end of every module, spaced-repetition flashcards (SM-2) built from every question and summary, a small games room, and an interactive mindmap.

## Print editions

In `exports/`:

- `gi-anatomy-handout-fa.pdf` — lessons and summaries
- `gi-anatomy-question-bank-fa.pdf` — question bank with answer keys
- `gi-anatomy-ch01.pdf` … `gi-anatomy-ch08.pdf` — one PDF per module, with its questions

The PDFs are typeset with the SEMUMS design studio: A4, clickable table of contents and bookmarks, studio cover, session covers with class-video QR codes, header, and footer.

## Running it locally

```bash
git clone https://github.com/shayanzahmatkesh/gi-anatomy.git
cd gi-anatomy
python -m http.server 8000
```

Then open `http://localhost:8000`. It is plain HTML, CSS, and JavaScript — no build step.

## Credits

- **Instructor:** Dr. Yaghoubinejad
- **Authors:** Shayan Zahmatkesh, Abolfazl Jafari, Kiana Gholamalizadeh, Shahrzad Sharifinejad, and Amirreza Abdolmohammadi
- **Course notes channel:** [@semums_med59jozve](https://t.me/semums_med59jozve)

For educational use. Please credit the authors and instructor if you reuse any part of it.
