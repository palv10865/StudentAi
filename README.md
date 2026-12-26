# BTech AI

An Android and web engineering study assistant with syllabus-aware learning guides, an adjustable voice tutor, and offline engineering tools.

## Download and website

- [Download the latest Android APK](https://github.com/palv10865/StudentAi/releases/latest/download/StudyMindAI.apk)
- [Browse all APK releases](https://github.com/palv10865/StudentAi/releases)
- [Open the GitHub Pages site](https://palv10865.github.io/StudentAi/)
- [View the GitHub Actions build and deployment history](https://github.com/palv10865/StudentAi/actions)

If the website is unavailable, enable **Settings → Pages → Build and deployment → Source: GitHub Actions** in the repository. Pushes to `main` deploy automatically; if you enable Pages after an earlier failed run, choose **Actions → Deploy to GitHub Pages → Run workflow** once.

## Features

- First-run university and course setup for Mumbai University non-autonomous students or autonomous SLRTCE students; change the profile anytime in Settings
- Study Hub menu with searchable shortcuts to chat history, syllabus, formula books, AI generators, and engineering tools
- Import an official syllabus PDF for on-device syllabus context in AI chat, flashcards, quizzes, summaries, and mind maps
- Expand supported SLRTCE course topics and build self-study guides with learning goals, prerequisites, worked examples, practice questions, and revision plans; general guidance is clearly distinguished from imported official syllabus content
- Downloadable flashcards, mind maps, summaries, full formula books, and individual formula topic sheets
- AI tutor with step-by-step explanations, image/PDF questions, generated quizzes, flashcards, summaries, and mind maps
- Offline library of 23 course PDFs with an in-app reader and a side-by-side AI tutor for document questions
- Hands-free voice chat with speech-to-text, spoken answers, selectable English device voices, adjustable pitch and pace, and calm or warm delivery styles
- Camera capture in a live in-app preview, alongside a separate photo-library upload option
- Offline calculator, graph plotter, unit converter, formula sheets, periodic table, logic gates, focus timer, GPA calculator, Ohm's law workbench, resistor-network calculator, resistor decoder, RC time-constant calculator, and binary/octal/decimal/hex converter
- Downloadable study materials; the app bundles its interface and study libraries for offline use
- Saved chat text conversations and optional tutor memory persist locally until deleted (uploaded images and PDFs are not stored)
- Android app with a 2.5-second launch screen

AI answers and generated content need internet access and a free NVIDIA API key. Enter the raw key beginning with `nvapi-` in Settings; do not prepend `Bearer` (the app adds it to requests). The Android app sends requests through its native HTTPS bridge. NVIDIA’s endpoint currently omits browser CORS permission headers, so direct calls from a hosted browser version may be blocked unless you configure a CORS-enabled HTTPS proxy; no paid hosting is bundled. The app defaults to NVIDIA’s Nemotron 3.5 Super VL 120B Free Endpoint; NVIDIA controls endpoint availability, rate limits, and free access. Voice recognition may also need a network connection or a speech service installed on the device. Spoken responses use your device's available speech engine; pitch and pace are adjustable, but voice timbre (including any metallic quality) depends on that engine. The app does not reproduce a character voice. Live camera capture requires camera permission and a secure app/site context; photo-library upload remains available separately. Chat history, study memory, voice preferences, and the key are stored on this device only; there is no account sync or cloud backup. Android uninstall or clearing app data may remove them. The key is sent directly to NVIDIA's API and is not secret from someone with access to the device or app. Create a key through the [NVIDIA API Catalog](https://build.nvidia.com/explore/discover), use a personal key, manage its access through NVIDIA, and do not enter it on a shared device.

Mumbai University course lists and formula groups remain general study guides because subjects vary by scheme and admission year. For autonomous SLRTCE students, **Syllabus & Modules** links the official syllabus PDFs and expands verified module names under supported courses. Use the linked PDF for the complete syllabus and elective details, including courses whose module names are not yet listed in-app. SLRTCE currently publishes only the first-year Cyber Security syllabus, so later years are not guessed or shown as official. Import the relevant PDF for syllabus-aware AI study help. Imported syllabus text and student settings stay on the device.

## Android releases and signing

GitHub Actions publishes an installable APK after each push to `main`. Without signing secrets, it is debug-signed; Android may require uninstalling an older debug APK before installing a newer one. Uninstalling removes local app data.

For stable update signing or Google Play submission, configure `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD` as repository Actions secrets. Never commit or share the upload keystore or passwords. Google Play App Signing is configured in Play Console; a GitHub release is a direct APK download, not a Play Store listing.

## Local development

Requires Node.js 22.13+ or 24+ and the Android SDK/Gradle toolchain.

```powershell
npm ci
npm run vendor
```

The vendored browser libraries and their licenses are copied into `vendor/` for the offline website and APK. Build the APK with:

```powershell
gradle --no-daemon -p android assembleDebug
```

Pinned browser libraries: Chart.js 4.4.0, DOMPurify 3.4.17, Highlight.js CDN assets 11.12.0, html2canvas 1.4.1, KaTeX 0.19.1, Marked 9.1.6, and PDF.js 4.10.38. Versions are locked in `package-lock.json`; update dependencies deliberately, regenerate `vendor/`, and run the APK workflow to verify packaging.

## Curriculum coverage

The Mumbai University path retains general four-year Computer Engineering and CSE Cyber Security guides. The autonomous SLRTCE path uses the official year-linked PDFs; Computer Engineering revisions differ by year (R-2026 for FY/TY and R-2025 for SY/Final Year), and Cyber Security currently has an official R-2026 first-year syllabus only.
