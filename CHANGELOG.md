# Changelog

All notable changes to **Aithra Browser** (`com.thanos.aithra`).

Aithra is a privacy-focused Android browser (Android 8.0+) built on Android System WebView (Chromium). It has no ads, trackers, crypto, or telemetry, and it does not connect to developer servers. Every public release uses the same signing key, so a newer APK installs over the previous one and keeps bookmarks and settings. The app is not on Google Play; install it manually from the APK.

The format follows [Keep a Changelog](https://keepachangelog.com/). Versions are listed from newest to oldest.

A Greek version of these notes follows the English section.

---

## [1.7-beta] — PayPal donations and English interface

- **Please Donate** now opens PayPal Donate ([https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR](https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR)). It stays a quiet option in the main menu, in Settings (including About), and as a small chip on the home screen. No pop-ups.
- **English interface** on devices whose language is not Greek. Greek devices keep the Greek interface. Default Speed Dial labels and the tab switcher follow the same rule.
- The **About** screen now shows the installed version instead of a fixed label.
- APK: `versionCode 8`, `versionName 1.7-beta`, `3,946,585` bytes (3.76 MB).
- SHA-256: `7f54168b5aef94a480bf6b707ae42bf561e9527233ab2639e4cef8cc9a85779d`.
- Direct download: [Aithra-1.7-beta.apk](https://github.com/Thanos1312/Aithra/releases/download/v1.7-beta/Aithra-1.7-beta.apk).
- Same signing key as earlier builds, so it installs over the previous beta and keeps your data.

## [1.6-beta] — Encrypted backup, local Wi-Fi transfer, and password vault

**Offline encrypted backup, zero-server local transfer, and a local password vault. The GitHub auto-updater from 1.5-beta remains available.**

### Added

- **Offline AES-256-GCM encrypted backup** as a `.aithra` file:
  - Key derivation with **PBKDF2-HMAC-SHA256** and **120,000 iterations**.
  - Restore with **Merge** or **Replace**.
- **Zero-server local Wi-Fi transfer**:
  - Pair with a **6-digit PIN** and a **QR code**.
  - **Android-to-Android** and **Android-to-PC** (browser) transfer on the same local network.
  - The transfer session **stops automatically after 5 minutes**.
- **Local encrypted password vault**:
  - Secrets protected with **Android Keystore AES-256-GCM**.
  - **Android WebView Autofill** for saved logins.
- **GitHub Auto-Updater** remains available: automatic check at most once every 24 hours, manual check in **Settings → About**, confirmation before download, SHA-256 verification, and handoff to Android’s installer.

### Verification

- APK: `versionCode 7`, `versionName 1.6-beta`, `3,933,733` bytes (3.75 MB).
- SHA-256: `05c7d35574bb67fe46273d366086dc8f44d3080d65df3ce23b8ac9271f317c0b`.
- Direct download: [Aithra-1.6-beta.apk](https://focus-nest-studio.vercel.app/downloads/Aithra-1.6-beta.apk).

---

## [1.5-beta] — Built-in GitHub Auto-Updater

**In-app updates from GitHub, with user confirmation before every download.**

### Added

- Automatic and manual update checks against **`Thanos1312/Aithra`**:
  - Primary source: GitHub Releases (`/releases/latest`), with automatic fallback to this repository’s `update.json`.
  - Silent background check at most once every 24 hours on startup (no noisy errors if the device is offline or already up to date).
  - New **Check for updates** option in **Settings → About**, with the current version shown (`1.5-beta`).
- User confirmation and a safer install path:
  - A Material 3 dialog shows the release notes and APK size. No download or install starts until the user taps **Update now**.
  - Automatic download with a progress bar (and a cancel button), an allowlist of permitted HTTPS hosts, and **SHA-256** verification when a hash is provided.
  - Automatic check for the *Install unknown apps* permission, with a direct jump to Android settings and automatic launch of the installer once permission is granted.

### Verification

- APK: `versionCode 6`, `versionName 1.5-beta`, `3,883,917` bytes (3.70 MB).
- SHA-256: `9cc38ae2d3cd288b1bfdf044028e1e68e489870e005315f69210246631e6f4d9`.
- Build, unit tests, and signature were checked on desktop (`apksigner verify` + `aapt2`, same certificate as `1.4-beta`).
- This beta has **not yet been tested on a physical Android phone**.

---

## [1.4-beta] — Please Donate & YouTube ad-blocking

**Development support and a new YouTube ad-blocking layer.**

### Added

- Quiet **Please Donate** button that opens [https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR](https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR) in the PayPal app or the browser, with a safe fallback inside Aithra. It appears in the main menu, in Settings (including About), and as a small chip at the bottom of the home screen. No pop-ups.
- New YouTube ad-blocking layer (when blocking is enabled):
  - Network blocking of ad endpoints (`doubleclick.net`, `googlesyndication.com`, `googleadservices.com`, `/pagead/`, `/api/stats/ads`, `/ptracking`, `/get_midroll_info`, and ad parameters `oad=` / `adformat=` / `ctier=L` on `googlevideo.com/videoplayback`) without blocking regular videos.
  - Dedicated CSS and JavaScript for `youtube.com` / `m.youtube.com` that hides ad slots, strips `adPlacements` / `playerAds` / `adSlots` from player responses, and automatically mutes / skips a pre-roll if one still appears.

### Verification

- APK: `versionCode 5`, `versionName 1.4-beta`, `3,869,313` bytes (3.69 MB).
- SHA-256: `879ae43f940a1127ae696985b22da1ddce3c4ba42e1bb43abd06c330d6b2c7a4`.
- Build and signature were checked on desktop (`apksigner verify` + `aapt2`).
- This beta has **not yet been tested on a physical Android phone**.
- YouTube periodically changes its player structure, so weekly filter maintenance matters.

---

## [1.3] — Opera-inspired liquid glass layout

### Changed

- New bottom bar: address field on top and five buttons below (Back, Forward, Home, Tabs, Menu). The shield with the blocked-item counter sits inside the address bar.
- Home screen:
  - Search in the centre, with quick buttons for a private tab and bookmarks.
  - Speed Dial with rounded tiles and a **+** button. Long-press to rename, delete, or move.
  - New menu item **Add to Speed Dial**.
- Tabs:
  - Separate Regular / Private sections, grid or list view.
  - Search open tabs and restore recently closed tabs.
- Main menu: quick toggles (blocking, dark pages, desktop, history) and a clean options list.
- Settings split into categories: Appearance, Search, Privacy & security, Content, Filter lists, Data, About.

### Fixed

- Icons no longer cover text. Spacing is corrected and buttons are at least 48dp.
- Content is no longer hidden behind system bars, the camera cutout, or the keyboard.
- Layout adapts to large text (up to 2×) and narrow screens (320dp).
- Checked with automated screenshots.
- More resilient startup on devices with an older WebView.

---

## [1.2] — Eight colour themes

### Added

- Eight themes with their own colours, animated bubbles, glass tint, and accent:
  - Dark: Midnight, Ocean, Amethyst, Graphite (OLED).
  - Light: Dawn, Mint, Lavender, Sand.
- In **Auto** mode you pick one light theme and one dark theme.
- Live preview cards in first-run setup and in Settings.
- WCAG AA contrast check on every theme: 2,144 checks, 0 failures.

---

## [1.1] — Light / Dark / Auto

### Added

- Light / Dark / Auto theme choice in first-run setup and in Settings. Applied immediately.
- The first-run VPN recommendation screen lists free plans first (Proton VPN Free, hide.me Free, Windscribe Free, PrivadoVPN Free) and paid plans after (Mullvad, IVPN, Proton VPN Plus).

### Fixed

- Contrast: dark text on dark glass. A translucent backdrop behind text keeps it readable wherever the bubbles move.

---

## [1.0] — First release

### Protections

- Offline ad and tracker blocking (~98,000 EasyList / EasyPrivacy / Peter Lowe rules), with empty ad frames collapsed. Filter lists update only when you ask.
- HTTPS-Only, third-party cookie blocking, anti-fingerprinting, WebRTC IP-leak protection, GPC/DNT.
- Cookie-banner hiding, popup and sneaky-redirect blocking, no autoplay.
- Per-site shields and permissions.

### Privacy

- Private tabs, clear-on-exit, biometric lock, screenshot blocking.

### Search

- Clean Search (SearXNG) by default; also DuckDuckGo, Brave Search, Startpage, Mojeek, or a custom engine.

### Browsing

- Tabs, bookmarks with HTML import/export (Chrome / Firefox / Brave compatible) and JSON.
- History (can be disabled), downloads, Reader Mode, find in page, desktop mode, dark pages, share.

### Design

- Liquid glass UI and a Greek interface.

---

## Known limitations

- Built on System WebView, so Brave/Chromium-level features (for example Tor tabs or a full filter engine) are not available.
- Sites cannot access camera, microphone, or location, because the app does not request those permissions.
- Public SearXNG instances may show a bot check or rate-limit requests.

---

# Αλλαγές

Ιδιωτικός browser για Android (Android 8.0+), μηχανή Android System WebView (Chromium).  
Χωρίς διαφημίσεις, trackers, crypto ή telemetry, και καμία σύνδεση σε δικούς μας servers.  
Πακέτο: `com.thanos.aithra`. Όλες οι εκδόσεις έχουν την ίδια υπογραφή, οπότε κάθε νέα εγκαθίσταται πάνω στην προηγούμενη.  
Δεν υπάρχει στο Play Store· η εγκατάσταση γίνεται χειροκίνητα («εγκατάσταση άγνωστων εφαρμογών»).

## 1.7-beta

- Το **«Please Donate»** ανοίγει πλέον το PayPal Donate αντί για τον προηγούμενο σύνδεσμο δωρεάς.
- **Αγγλικό περιβάλλον** σε συσκευές που δεν είναι στα ελληνικά. Οι ελληνικές συσκευές κρατούν το ελληνικό περιβάλλον.
- Η οθόνη **Σχετικά** δείχνει πλέον την εγκατεστημένη έκδοση.
- APK: `versionCode 8`, `versionName 1.7-beta`, `3.946.585 bytes`, SHA-256 `7f54168b5aef94a480bf6b707ae42bf561e9527233ab2639e4cef8cc9a85779d`.

## 1.6-beta

**Κρυπτογραφημένο αντίγραφο ασφαλείας, τοπική μεταφορά Wi-Fi και θησαυροφυλάκιο κωδικών**

- **Κρυπτογραφημένο αντίγραφο ασφαλείας εκτός σύνδεσης** σε αρχείο `.aithra`:
  - Κρυπτογράφηση **AES-256-GCM**.
  - Παραγωγή κλειδιού με **PBKDF2-HMAC-SHA256** και **120.000 επαναλήψεις**.
  - Επαναφορά με **Συγχώνευση** ή **Αντικατάσταση**.
- **Τοπική μεταφορά μέσω Wi-Fi χωρίς server**:
  - Σύζευξη με **PIN 6 ψηφίων** και **κωδικό QR**.
  - Μεταφορά **Android προς Android** και **Android προς υπολογιστή** μέσω browser, στο ίδιο τοπικό δίκτυο.
  - Η συνεδρία μεταφοράς **σταματά αυτόματα μετά από 5 λεπτά**.
- **Τοπικό κρυπτογραφημένο θησαυροφυλάκιο κωδικών**:
  - Προστασία με **Android Keystore AES-256-GCM**.
  - **Αυτόματη συμπλήρωση Android WebView** για αποθηκευμένες συνδέσεις.
- Ο **μηχανισμός ενημερώσεων από το GitHub** παραμένει διαθέσιμος: αυτόματος έλεγχος το πολύ μία φορά ανά 24 ώρες, χειροκίνητος έλεγχος στις **Ρυθμίσεις → Σχετικά**, επιβεβαίωση πριν από τη λήψη, επαλήθευση SHA-256 και παράδοση στον εγκαταστάτη του Android.
- **Σημείωση ελέγχου:** Το APK (`versionCode 7`, `versionName 1.6-beta`, `3.933.733 bytes`, SHA-256 `05c7d35574bb67fe46273d366086dc8f44d3080d65df3ce23b8ac9271f317c0b`) είναι διαθέσιμο από το [Aithra-1.6-beta.apk](https://focus-nest-studio.vercel.app/downloads/Aithra-1.6-beta.apk).

## 1.5-beta

**Ενσωματωμένος μηχανισμός ενημερώσεων (GitHub Auto-Updater)**

- **Αυτόματος & χειροκίνητος έλεγχος ενημερώσεων από το GitHub** (`Thanos1312/Aithra`):
  - Πρωτεύουσα πηγή: GitHub Releases (`/releases/latest`), με αυτόματο fallback στο `update.json` του repository.
  - Αυτόματος σιωπηλός έλεγχος στο παρασκήνιο το πολύ μία φορά ανά 24 ώρες κατά την εκκίνηση (χωρίς ενοχλητικά σφάλματα αν η συσκευή είναι εκτός σύνδεσης ή ήδη ενημερωμένη).
  - Νέα επιλογή **«Έλεγχος ενημερώσεων»** στις *Ρυθμίσεις → Σχετικά* με ένδειξη της τρέχουσας έκδοσης (`1.5-beta`).
- **Επιβεβαίωση χρήστη & ασφαλής εγκατάσταση:**
  - Εμφανίζεται παράθυρο Material 3 με σημειώσεις έκδοσης και μέγεθος APK — καμία λήψη ή εγκατάσταση δεν ξεκινά χωρίς ο χρήστης να πατήσει **«Ενημέρωση τώρα»**.
  - Αυτόματη λήψη με μπάρα προόδου (και κουμπί ακύρωσης), έλεγχος allowlist επιτρεπόμενων HTTPS hosts και επαλήθευση **SHA-256** (όταν παρέχεται).
  - Αυτόματος έλεγχος άδειας *«Εγκατάσταση άγνωστων εφαρμογών»* με άμεσο άνοιγμα των ρυθμίσεων Android και αυτόματη εκκίνηση του εγκαταστάτη μόλις δοθεί η άδεια.
- **Σημείωση ελέγχου:** Το APK (`versionCode 6`, `versionName 1.5-beta`, `3.883.917 bytes`, SHA-256 `9cc38ae2d3cd288b1bfdf044028e1e68e489870e005315f69210246631e6f4d9`) έχει ελεγχθεί ως προς το build, τα unit tests και την υπογραφή στον υπολογιστή (`apksigner verify` + `aapt2`, ίδιο πιστοποιητικό με την `1.4-beta`), **δεν έχει δοκιμαστεί ακόμα σε φυσικό τηλέφωνο Android**.

## 1.4-beta

**Υποστήριξη ανάπτυξης («Please Donate») και αποκλεισμός διαφημίσεων στο YouTube**

- Νέο διακριτικό κουμπί **«Please Donate»** (ανοίγει το `https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR` στην εφαρμογή PayPal ή στον browser, με ασφαλές fallback μέσα στο Aithra) στο κύριο μενού, στις Ρυθμίσεις (και στην ενότητα «Σχετικά») και ως μικρό chip στο κάτω μέρος της αρχικής οθόνης — χωρίς popups ή ενοχλητικά παράθυρα.
- **Νέο επίπεδο αποκλεισμού διαφημίσεων για το YouTube** (όταν ο αποκλεισμός είναι ενεργός):
  - Δικτυακός αποκλεισμός ad endpoints (`doubleclick.net`, `googlesyndication.com`, `googleadservices.com`, `/pagead/`, `/api/stats/ads`, `/ptracking`, `/get_midroll_info` και παραμέτρων διαφημίσεων `oad=` / `adformat=` / `ctier=L` στο `googlevideo.com/videoplayback`), χωρίς να μπλοκάρονται τα κανονικά βίντεο.
  - Ειδικό CSS και JavaScript για `youtube.com` / `m.youtube.com` που κρύβει ad slots, καθαρίζει τα `adPlacements` / `playerAds` / `adSlots` από τις απαντήσεις του player και κάνει αυτόματη σίγαση/παράλειψη αν εμφανιστεί pre-roll διαφήμιση.
- **Σημείωση ελέγχου:** Το APK (`versionCode 5`, `versionName 1.4-beta`, `3.869.313 bytes`, SHA-256 `879ae43f940a1127ae696985b22da1ddce3c4ba42e1bb43abd06c330d6b2c7a4`) έχει ελεγχθεί ως προς το build και την υπογραφή στον υπολογιστή (`apksigner verify` + `aapt2`), **δεν έχει δοκιμαστεί ακόμα σε φυσικό τηλέφωνο Android**. Επίσης, το YouTube αλλάζει περιοδικά τη δομή του player του.

## 1.3

**Διάταξη εμπνευσμένη από τον Opera, σε στυλ liquid glass**

- Νέα κάτω μπάρα: διεύθυνση πάνω και πέντε κουμπιά από κάτω (Πίσω, Μπροστά, Αρχική, καρτέλες, Μενού). Η ασπίδα με τον μετρητή αποκλεισμών βρίσκεται μέσα στη γραμμή διεύθυνσης.
- Αρχική σελίδα:
  - Αναζήτηση στο κέντρο, γρήγορα κουμπιά για ιδιωτική καρτέλα και σελιδοδείκτες.
  - Speed Dial με στρογγυλεμένα πλακίδια και κουμπί «+». Παρατεταμένο πάτημα για μετονομασία, διαγραφή ή μετακίνηση.
  - Νέα επιλογή μενού «Προσθήκη στο Speed Dial».
- Καρτέλες:
  - Ξεχωριστές ενότητες Κανονικές/Ιδιωτικές, προβολή σε πλέγμα ή λίστα.
  - Αναζήτηση στις ανοιχτές καρτέλες, επαναφορά πρόσφατα κλειστών.
- Κύριο μενού: γρήγοροι διακόπτες (αποκλεισμός, σκούρες σελίδες, desktop, ιστορικό) και καθαρή λίστα επιλογών.
- Ρυθμίσεις χωρισμένες σε κατηγορίες: Εμφάνιση, Αναζήτηση, Απόρρητο & ασφάλεια, Περιεχόμενο, Λίστες φίλτρων, Δεδομένα, Σχετικά.

**Διορθώσεις διάταξης**

- Τα εικονίδια δεν καλύπτουν πια κείμενο. Σωστές αποστάσεις και κουμπιά τουλάχιστον 48dp.
- Το περιεχόμενο δεν κρύβεται πίσω από τις μπάρες συστήματος, την εγκοπή της κάμερας ή το πληκτρολόγιο.
- Προσαρμογή για μεγάλα γράμματα (έως 2×) και στενές οθόνες (320dp).
- Ελέγχθηκε με αυτόματα στιγμιότυπα οθόνης.
- Πιο ανθεκτική εκκίνηση σε συσκευές με παλιότερο WebView.

## 1.2

- 8 θέματα με δικά τους χρώματα, κινούμενες φούσκες, απόχρωση γυαλιού και accent:
  - Σκούρα: Μεσάνυχτα, Ωκεανός, Αμέθυστος, Γραφίτης (OLED).
  - Φωτεινά: Αυγή, Μέντα, Λεβάντα, Άμμος.
- Στη λειτουργία «Αυτόματο» επιλέγεις ένα φωτεινό και ένα σκούρο θέμα.
- Ζωντανές κάρτες προεπισκόπησης στην αρχική ρύθμιση και στις Ρυθμίσεις.
- Έλεγχος αντίθεσης WCAG AA σε όλα τα θέματα: 2.144 έλεγχοι, 0 αποτυχίες.

## 1.1

- Επιλογή θέματος Φωτεινό / Σκούρο / Αυτόματο, στην αρχική ρύθμιση και στις Ρυθμίσεις. Εφαρμόζεται αμέσως.
- Η οθόνη σύστασης VPN (μόνο στην πρώτη εκκίνηση) δείχνει πρώτα τα δωρεάν πλάνα (Proton VPN Free, hide.me Free, Windscribe Free, PrivadoVPN Free) και μετά τα επί πληρωμή (Mullvad, IVPN, Proton VPN Plus).
- Διόρθωση αντίθεσης: σκούρο κείμενο σε σκούρο γυαλί. Προστέθηκε ημιδιαφανές φόντο πίσω από το κείμενο ώστε να διαβάζεται όπου κι αν κινούνται οι φούσκες.

## 1.0 — πρώτη έκδοση

- **Προστασίες:**
  - Αποκλεισμός διαφημίσεων και trackers εκτός σύνδεσης (~98.000 κανόνες EasyList/EasyPrivacy/Peter Lowe), με απόκρυψη κενών πλαισίων. Η ενημέρωση λιστών γίνεται μόνο χειροκίνητα.
  - Μόνο HTTPS, αποκλεισμός cookies τρίτων, anti-fingerprinting, προστασία διαρροής IP (WebRTC), GPC/DNT.
  - Απόκρυψη cookie banners, αποκλεισμός popups και ύπουλων ανακατευθύνσεων, χωρίς αυτόματη αναπαραγωγή.
  - Ασπίδες και άδειες ανά ιστότοπο.
- **Ιδιωτικότητα:** ιδιωτικές καρτέλες, διαγραφή κατά την έξοδο, κλείδωμα με βιομετρικά, αποκλεισμός στιγμιότυπων οθόνης.
- **Αναζήτηση:** Clean Search (SearXNG) ως προεπιλογή· επίσης DuckDuckGo, Brave Search, Startpage, Mojeek ή προσαρμοσμένη.
- **Περιήγηση:**
  - Καρτέλες, σελιδοδείκτες με εισαγωγή/εξαγωγή HTML (συμβατή με Chrome/Firefox/Brave) και JSON.
  - Ιστορικό (απενεργοποιείται), λήψεις, λειτουργία ανάγνωσης, εύρεση στη σελίδα, desktop mode, σκούρες σελίδες, κοινοποίηση.
- **Σχεδίαση:** liquid glass, ελληνικό περιβάλλον.

## Γνωστοί περιορισμοί

- Βασίζεται στο System WebView: δεν υπάρχουν λειτουργίες επιπέδου Brave/Chromium (π.χ. Tor καρτέλες, πλήρης μηχανή φίλτρων).
- Οι ιστότοποι δεν έχουν πρόσβαση σε κάμερα, μικρόφωνο ή τοποθεσία, γιατί η εφαρμογή δεν ζητά αυτές τις άδειες.
- Τα δημόσια instances SearXNG μπορεί να ζητούν έλεγχο bot ή να περιορίζουν τα αιτήματα.
