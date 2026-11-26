# فِقْهُ الرُّوح: مصدر التطبيق

Source for the standalone Arabic RTL web app. Detailed lessons across purification, prayer, zakat, fasting, hajj, miscellaneous topics, Quran etiquette and inheritance (الفرائض), plus adhkar with meanings and a quick-situations (مواقف سريعة) section. Not reviewed by a religious scholar.

Content status: verification against printed sources is in progress. `node tools/review.js` currently reports 95 declared content gaps across 77 lessons and 550 school-difference rows. Treat any row marked "قيد الاستكمال" or "خارج نطاق هذا الدرس" as unfinished, not as a settled ruling.

## Quick start: edit and build
1. Clone the repo.
2. Edit the files listed below: lesson text in `data.js`, adhkar in `adhkar_data.js`, screens and behavior in `app.js`, looks in `style.css`.
3. Run `python3 build.py`. It writes `output/fiqh-alruh.html`, one self-contained file you open in any browser.
4. If you removed lesson ids on purpose, run `python3 build.py --approve-removal`.
5. Optional checks: `node tools/cdp.js` (needs Chrome), `node tools/review.js` (writes `output/fiqh-alruh-review-handoff.md`).
This repository has no tokens, passwords or signing keys. It starts with a clean single-commit history taken from the main branch of the original repo at version 0.37.

## Files
- `data.js`: fiqh content (lessons, evidence, school differences, quizzes, reflections, situations). Edit fiqh content here.
- `adhkar_data.js`: adhkar, tasbih and dua sections with sources and meaning cells (`window.ADHKAR_SECTIONS`).
- `calc_engine.js`: engine of an inheritance calculator that was built and then removed from the app on request. It is still inlined by build.py but nothing in the interface calls it.
- `gen/`: historical scripts that were used to write lesson content into data.js. They contain absolute paths from the original machine and are kept for reference only; you do not need them to edit or build.
- `app.js`: screens, routing, buttons, state, saving, search, quizzes, notes.
- `style.css`: colors, layout, dark mode.
- `fonts.css`: Amiri and IBM Plex Sans Arabic embedded as base64 (open fonts, SIL OFL) so the app works offline.
- `build.py`: joins the files above into one file, `output/fiqh-alruh.html`. Also checks content ids against `expected_ids.json`; pass `--approve-removal` when ids were removed on purpose.
- `android/`: minimal Android WebView wrapper (builds the signed APK from the HTML build; the signing keystore is not part of this repo).
- `tools/cdp.js`: automated check with headless Chrome (clicks through the screens, checks for errors and sideways scrolling, writes screenshots to `output/`).
- `tools/pdf.js`: makes a phone-sized PDF of the content, `output/fiqh-alruh-mobile.pdf`.

## What exists (77 lessons)
- الطهارة والوضوء: 15 lessons. الصلاة: 29. الزكاة والصدقة: 3. الصيام: 4. الحج والعمرة: 5. باب المتنوعات: 2. باب القرآن (أحكام القرآن وآدابه): 10. باب الفرائض (المواريث): 9.
- Also: adhkar (morning, evening, sleep, waking, tasbih, duas), quick situations (مواقف سريعة), personal notes and bookmarks, search, quizzes per lesson, terms key (مفتاح المصطلحات), settings (font, dark mode, daily goal, glass tap sound, vibration), manual backup.
- Coverage is partial in the shorter chapters (zakat 3 lessons, fasting 4, hajj 5 lessons); they are not complete treatments of those topics.

## What does NOT exist
- No inheritance calculator in the interface (removed). No tajweed, tafsir, audio or full mushaf. The «سُنّة اليوم» feature is not built.
- Not covered: pregnancy, khuntha, missing heir, dhawi al-arham and munasakhat as worked calculations; they appear only as lesson text.
- Content gaps are declared in the app as «قيد الاستكمال» (see the Content status line above); they are not filled from unread sources.

## Requirements
- Python 3 (build.py uses only the standard library)
- Node.js 22 or newer (cdp.js uses the built-in WebSocket and fetch)
- Google Chrome or Chromium. If the command is not `google-chrome`, set it: `CHROME=chromium node tools/cdp.js`

## Run (from this folder)
1. `python3 build.py` makes `output/fiqh-alruh.html`. Open it in any browser; it works without internet.
2. `node tools/cdp.js` expected last lines: `overflow false` and `errs []`.
3. `node tools/pdf.js` makes `output/fiqh-alruh-mobile.pdf`.

## Android APK
- `android/` builds a signed APK from `output/fiqh-alruh.html` with `android/build.sh` (see `android/README.md`). The signing keystore and its password are NOT in this repository. To build your own APK, create your own key (instructions at the top of `android/build.sh`). An update installs over an older version only if it is signed with the same key.
- `android/app/assets/index.html` is a copy of the web build that `build.sh` refreshes; you do not edit it by hand.

## Notes
- Saving: bookmarks, notes, progress and settings are stored in the browser (localStorage) on this device only. If storage is blocked they stay in memory until the page closes and a notice shows. Nothing syncs. Settings has a manual backup: "تجهيز النسخة" shows a text you copy and keep; pasting it back and pressing "استرجاع" (twice) restores notes, bookmarks and progress.
- Sources: every ruling has a source field in `data.js`. Items not checked against a source are marked "خارج نطاق هذا الدرس" (outside the scope of this lesson). Re-check evidence against published texts before changing it.
- Deployment: the same single HTML file can be put on any static host.

## Scholar-review handoff
`node tools/review.js` writes a review handoff markdown file from `data.js`: every lesson, its sources, and every school cell that has no documented position. Review comments can be tied to a lesson id and a khilaf row id. The app is an intermediate preview and has not been reviewed by a scholar.
Visual checks: `node tools/vis.js` (tablet, dark, large font screenshots). Content checks: `LESSONS=a,b node tools/cdp.js`.
