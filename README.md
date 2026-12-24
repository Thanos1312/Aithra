<div align="center">

# Aithra Browser — Privacy-Focused Android Browser (`v1.7 Beta`)

**Private browsing, clean as a clear sky.**  
A free Android browser with built-in ad and tracker blocking, private tabs, Speed Dial, and Material 3 themes. No ads, no telemetry, and no developer servers.

[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#android-80-compatibility)
[![Version 1.7-beta](https://img.shields.io/badge/Version-1.7--beta-6C4DFF?style=for-the-badge)](CHANGELOG.md)
[![Weekly Updates](https://img.shields.io/badge/Updates-Weekly-0EA5E9?style=for-the-badge)](#weekly-updates)
[![Please Donate](https://img.shields.io/badge/Please%20Donate-PayPal-EC4899?style=for-the-badge)](https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR)

**[Screenshots](#screenshots)** · **[Download APK](#download)** · **[Weekly Updates](#weekly-updates)** · **[Install](#install-on-android)** · **[Features](#key-features)** · **[Donate](#please-donate)** · **[Ελληνικά](#ελληνικά)**

</div>

---

## Screenshots

Real Aithra screens from the current Android build.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/home-speeddial.png" alt="Aithra Speed Dial home screen with Clean Search, private tab, bookmarks, and favourite site tiles" width="240">
    </td>
    <td align="center" width="33%">
      <img src="assets/tabs.png" alt="Aithra tab switcher with regular and private tabs in a dark grid" width="240">
    </td>
    <td align="center" width="33%">
      <img src="assets/settings-themes.png" alt="Aithra Appearance settings with Light, Dark, Auto, and Material 3 colour themes" width="240">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Speed Dial Home</strong><br>Clean Search, private tab, bookmarks, and favourite tiles</td>
    <td align="center"><strong>Tab Switcher</strong><br>Regular and private tabs, search, and a new-tab button</td>
    <td align="center"><strong>Settings &amp; Material 3 Themes</strong><br>Light / Dark / Auto, plus live theme preview cards</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/privacy-shields.png" alt="Aithra Privacy &amp; security settings with ad, tracker, cookie, and fingerprinting shields" width="240">
    </td>
    <td align="center" width="50%">
      <img src="assets/settings-donate.png" alt="Aithra Settings with the Please Donate option" width="240">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Privacy &amp; Shields</strong><br>Ad and tracker blocking, cookie controls, and anti-fingerprinting</td>
    <td align="center"><strong>Settings &amp; Please Donate</strong><br>All settings in one place, plus an optional PayPal donation</td>
  </tr>
</table>


---

## What Aithra is

**Aithra Browser** is a privacy-focused browser for **Android 8.0+**. It uses Android System WebView (Chromium) and is built for people who want a quiet, independent browser:

- Built-in blocking of ads and trackers
- Private tabs and per-site shields
- A home screen with **Speed Dial**
- **Material 3** light, dark, and colour themes
- **Reader Mode**, bookmarks import/export, and private search
- **Offline AES-256-GCM encrypted backup** (`.aithra`), **local Wi-Fi transfer**, and a **local password vault**
- A **built-in GitHub auto-updater** that checks `Thanos1312/Aithra` and asks before installing
- **Weekly updates** that install over the previous APK and keep your data

Aithra is **100% free**. It is distributed as an APK, outside Google Play. Package ID: `com.thanos.aithra`.

---

## Download

| | |
|---|---|
| **Direct APK** | [Aithra-1.7-beta.apk](https://github.com/Thanos1312/Aithra/releases/download/v1.7-beta/Aithra-1.7-beta.apk) · **3.76 MB** (`3,946,585` bytes) |
| **Package ID** | `com.thanos.aithra` |
| **Version** | `1.7-beta` (`versionCode 8`) |
| **Android** | 8.0+ (API 26–34) |
| **Signature** | APK Signature Scheme v2 verified |
| **SHA-256** | `7f54168b5aef94a480bf6b707ae42bf561e9527233ab2639e4cef8cc9a85779d` |
| **Update manifest** | [`update.json`](update.json) |

Need a shorter install sheet? See **[INSTALL_ANDROID.md](INSTALL_ANDROID.md)**. Full version history: **[CHANGELOG.md](CHANGELOG.md)**.

---

## Weekly Updates

**New Aithra updates arrive every week.**

Each weekly APK typically includes:

- YouTube ad-blocking filter maintenance
- Privacy improvements
- Bug fixes
- UI polish

Updating is simple and keeps your data:

1. From **1.5-beta** onward, Aithra can check GitHub for a newer build and ask you before downloading. You can also download the new weekly `Aithra-*.apk` yourself. Current public build: **1.7-beta**.
2. Confirm the update, or open the downloaded APK and tap **Install**.
3. Android upgrades Aithra **in place**. Your bookmarks, Speed Dial, themes, and settings stay on the phone.

Every public build uses the same package ID and the same signing key, so a newer APK installs over the previous one. You do not need to uninstall first.

---

## Install on Android

Complete step-by-step guide. The same steps work for the first install and for weekly updates.

### 1. Download the APK

On your Android phone, download [`Aithra-1.7-beta.apk`](https://github.com/Thanos1312/Aithra/releases/download/v1.7-beta/Aithra-1.7-beta.apk).

### 2. Open the downloaded file

Open `Aithra-1.7-beta.apk` from your browser’s **Downloads** list or from the **Files** app.

### 3. Allow installs from this source

If Android shows *“For your security, your phone isn’t allowed to install unknown apps from this source”*:

1. Tap **Settings**.
2. Enable **Allow from this source**.

### 4. Install

Return to the installer and tap **Install**.

### 5. Google Play Protect

Because Aithra is distributed outside Google Play, Play Protect may show *“Play Protect doesn’t recognize this app’s developer”*.

Tap **More details** → **Install anyway**.

### 6. Optional integrity check

On a computer, after downloading the APK:

```bash
sha256sum Aithra-1.7-beta.apk
```

The hash must be:

```text
7f54168b5aef94a480bf6b707ae42bf561e9527233ab2639e4cef8cc9a85779d
```

### 7. Weekly updates

From **1.5-beta**, use **Settings → About → Check for updates**, or download the new weekly APK and tap **Install**. Android upgrades Aithra in place and keeps your bookmarks, Speed Dial, and themes. The in-app updater always asks before downloading, verifies SHA-256, and then hands the APK to Android’s installer.

Stuck? See the troubleshooting section in **[INSTALL_ANDROID.md](INSTALL_ANDROID.md)**.

---

## Key Features

### Privacy Shields

Aithra blocks ads and trackers on the device, without sending your browsing to a developer server.

- Offline ad and tracker blocking (~98,000 EasyList / EasyPrivacy / Peter Lowe rules), with empty ad frames collapsed
- **HTTPS-Only** mode
- Third-party cookie blocking
- **WebRTC** IP-leak protection
- Anti-fingerprinting, GPC, and DNT
- Cookie-banner hiding, popup blocking, and no autoplay
- Per-site shields and permissions
- Private tabs, optional clear-on-exit, biometric lock, and screenshot blocking

The home screen shows how many protections are active. Sites cannot use camera, microphone, or location, because Aithra does not request those permissions.

### YouTube ad-blocking

When blocking is on, Aithra uses three layers on YouTube:

1. **Network blocking** of ad endpoints such as `doubleclick.net`, `googlesyndication.com`, `googleadservices.com`, `/pagead/`, `/api/stats/ads`, `/ptracking`, and `/get_midroll_info`, plus ad parameters on `googlevideo.com/videoplayback`. Regular videos keep playing.
2. **Player JSON stripping** of `adPlacements`, `playerAds`, and `adSlots`, plus CSS that hides leftover ad slots on `youtube.com` and `m.youtube.com`.
3. **Auto-skip / mute** if a pre-roll still appears.

YouTube changes its player from time to time, which is one reason weekly filter updates matter.

### Speed Dial

The home screen is built around search and Speed Dial:

- Clean Search in the centre
- Quick buttons for a private tab and bookmarks
- Rounded Speed Dial tiles for favourite sites
- A **+** tile to add a site
- Long-press a tile to rename, delete, or move it
- Menu action **Add to Speed Dial**

### Material 3 Themes

Appearance settings offer **Light**, **Dark**, and **Auto**. In Auto, you choose one light theme and one dark theme; Aithra follows the phone.

Eight colour themes, each with its own accent and live preview card:

| Light | Dark |
|---|---|
| Dawn | Midnight |
| Mint | Ocean |
| Lavender | Amethyst |
| Sand | Graphite (OLED) |

Theme contrast was checked against WCAG AA.

### Reader Mode

Reader Mode strips a page down to the article text. You also get find-in-page, desktop mode, dark pages, downloads, history (can be turned off), and share.

### Bookmarks import/export

Bookmarks can be imported and exported as:

- **HTML**, compatible with Chrome, Firefox, and Brave
- **JSON**

That makes it easy to bring bookmarks from another browser, or to keep a backup before a phone change.

### Search

Default search is **Clean Search** (SearXNG). You can also choose DuckDuckGo, Brave Search, Startpage, Mojeek, or a custom engine.

### Offline encrypted backup (`.aithra`)

From **1.6-beta**, Aithra can export and restore an **offline AES-256-GCM** backup file:

- File type: **`.aithra`**
- Key derivation: **PBKDF2-HMAC-SHA256** with **120,000 iterations**
- Restore modes: **Merge** (combine with data already on the phone) or **Replace** (overwrite local data with the backup)
- The backup stays on the device or on storage you choose. It is not uploaded to a developer server.

### Zero-server local Wi-Fi transfer

Move Aithra data between devices on the same Wi-Fi, with no Aithra cloud:

- Pair with a **6-digit PIN** and a **QR code**
- **Phone-to-phone** (Android to Android) and **phone-to-PC** in a browser
- The local transfer session **stops automatically after 5 minutes**

### Local encrypted password vault

- Passwords stay in a **local encrypted vault** protected with **Android Keystore AES-256-GCM**
- **Android WebView Autofill** can fill saved logins on sites you visit
- Vault data is not sent to a developer server

### Built-in GitHub Auto-Updater

From **1.5-beta**, Aithra can update itself from **`Thanos1312/Aithra`**:

- **Automatic check** in the background at most once every **24 hours** on startup. If the phone is offline or already up to date, the check stays quiet.
- **Manual check** in **Settings → About**, with the current version shown (`1.7-beta`).
- Primary source is GitHub Releases (`/releases/latest`), with fallback to this repository’s [`update.json`](update.json).
- A Material 3 dialog shows the release notes and APK size. **Nothing downloads or installs until you confirm.**
- Download progress with a cancel button, an HTTPS host allowlist, and **SHA-256** verification when a hash is provided.
- If Android needs *Install unknown apps*, Aithra opens that setting and then hands the APK to **Android’s installer**.

### Android 8.0+ compatibility

| Requirement | Detail |
|---|---|
| Minimum OS | **Android 8.0 (Oreo)** |
| API range | 26–34 |
| Engine | Android System WebView (Chromium) |
| Package | `com.thanos.aithra` |
| Distribution | Sideloaded APK, not Google Play |

The layout is built for phones, including large text (up to 2×) and narrow screens (320dp). Content stays clear of system bars, the camera cutout, and the keyboard.

### Also included

- Opera-inspired bottom bar: address field, Back, Forward, Home, Tabs, Menu
- Tab grid or list, Regular / Private sections, tab search, restore recently closed tabs
- Settings grouped into Appearance, Search, Privacy & security, Content, Filter lists, Data, and About
- English interface on non-Greek devices, Greek interface on Greek devices, plus this bilingual project page

---

## Please Donate

<div align="center">

**[Please Donate ❤️](https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR)**

**Aithra is 100% free.** No ads. No tracking. No subscription.

If the browser is useful to you, a small donation via PayPal helps keep weekly filter updates, privacy work, and bug fixes going.

**[https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR](https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR)**

</div>

Inside the app, **Please Donate** is a quiet button in the main menu, in Settings (including About), and as a small chip on the home screen. There are no pop-ups.

---

## Ελληνικά

<div align="center">

**[Στιγμιότυπα](#στιγμιότυπα)** · **[Λήψη APK](#λήψη)** · **[Εβδομαδιαίες ενημερώσεις](#εβδομαδιαίες-ενημερώσεις)** · **[Εγκατάσταση](#εγκατάσταση-σε-android)** · **[Δυνατότητες](#δυνατότητες)** · **[Δωρεά](#please-donate-1)** · **[English](#screenshots)**

</div>

**Aithra Browser** είναι δωρεάν browser για **Android 8.0+** με έμφαση στην ιδιωτικότητα. Έκδοση **`v1.7 Beta`**. Χωρίς διαφημίσεις, χωρίς tracking, χωρίς λογαριασμό και χωρίς σύνδεση σε δικούς μας servers.

### Στιγμιότυπα

Πραγματικές οθόνες του Aithra από την τρέχουσα έκδοση Android.

<table>
  <tr>
    <td align="center" width="33%">
      <img src="assets/home-speeddial.png" alt="Αρχική οθόνη Aithra με Speed Dial, Clean Search, ιδιωτική καρτέλα και σελιδοδείκτες" width="240">
    </td>
    <td align="center" width="33%">
      <img src="assets/tabs.png" alt="Εναλλαγή καρτελών Aithra με κανονικές και ιδιωτικές καρτέλες" width="240">
    </td>
    <td align="center" width="33%">
      <img src="assets/settings-themes.png" alt="Ρυθμίσεις εμφάνισης Aithra με θέματα Material 3" width="240">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Αρχική Speed Dial</strong><br>Clean Search, ιδιωτική καρτέλα, σελιδοδείκτες και αγαπημένα</td>
    <td align="center"><strong>Εναλλαγή καρτελών</strong><br>Κανονικές και ιδιωτικές καρτέλες, αναζήτηση και νέα καρτέλα</td>
    <td align="center"><strong>Ρυθμίσεις &amp; θέματα Material 3</strong><br>Φωτεινό / Σκούρο / Αυτόματο και κάρτες προεπισκόπησης</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/privacy-shields.png" alt="Ρυθμίσεις απορρήτου Aithra με ασπίδες για διαφημίσεις, trackers, cookies και fingerprinting" width="240">
    </td>
    <td align="center" width="50%">
      <img src="assets/settings-donate.png" alt="Ρυθμίσεις Aithra με την επιλογή Please Donate" width="240">
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Απόρρητο &amp; ασπίδες</strong><br>Αποκλεισμός διαφημίσεων και trackers, cookies και anti-fingerprinting</td>
    <td align="center"><strong>Ρυθμίσεις &amp; Please Donate</strong><br>Όλες οι ρυθμίσεις μαζί και προαιρετική δωρεά μέσω PayPal</td>
  </tr>
</table>


### Τι είναι το Aithra

Browser για Android με αποκλεισμό διαφημίσεων και trackers, ιδιωτικές καρτέλες, Speed Dial, θέματα Material 3, λειτουργία ανάγνωσης και εισαγωγή/εξαγωγή σελιδοδεικτών. Από την **1.7-beta** υπάρχουν κρυπτογραφημένο αντίγραφο ασφαλείας `.aithra`, τοπική μεταφορά μέσω Wi-Fi και τοπικό θησαυροφυλάκιο κωδικών. Από την **1.5-beta** υπάρχει ενσωματωμένος μηχανισμός ενημερώσεων από το GitHub (`Thanos1312/Aithra`), που ρωτά πάντα πριν από τη λήψη. Οι ενημερώσεις έρχονται κάθε εβδομάδα και εγκαθίστανται πάνω στην προηγούμενη έκδοση, χωρίς να χάνονται τα δεδομένα σου.

Πακέτο: `com.thanos.aithra`. Δεν υπάρχει στο Google Play.

### Λήψη

| | |
|---|---|
| **Άμεση λήψη APK** | [Aithra-1.7-beta.apk](https://github.com/Thanos1312/Aithra/releases/download/v1.7-beta/Aithra-1.7-beta.apk) · **3.76 MB** (`3.946.585` bytes) |
| **Package ID** | `com.thanos.aithra` |
| **Έκδοση** | `1.7-beta` (`versionCode 8`) |
| **Android** | 8.0+ (API 26–34) |
| **Υπογραφή** | APK Signature Scheme v2 verified |
| **SHA-256** | `7f54168b5aef94a480bf6b707ae42bf561e9527233ab2639e4cef8cc9a85779d` |
| **Αρχείο ενημέρωσης** | [`update.json`](update.json) |

Σύντομος οδηγός: **[INSTALL_ANDROID.md](INSTALL_ANDROID.md)**. Ιστορικό εκδόσεων: **[CHANGELOG.md](CHANGELOG.md)**.

### Εβδομαδιαίες ενημερώσεις

**Νέες ενημερώσεις του Aithra έρχονται κάθε εβδομάδα.**

Κάθε εβδομαδιαίο APK περιλαμβάνει συνήθως:

- συντήρηση φίλτρων αποκλεισμού διαφημίσεων στο YouTube
- βελτιώσεις ιδιωτικότητας
- διορθώσεις σφαλμάτων
- γυάλισμα της διεπαφής

Η ενημέρωση είναι απλή και **δεν χάνεις** σελιδοδείκτες ή ρυθμίσεις:

1. Από την **1.5-beta**, το Aithra μπορεί να ελέγξει το GitHub για νεότερη έκδοση και να σε ρωτήσει πριν από τη λήψη. Μπορείς επίσης να κατεβάσεις μόνος σου το νέο εβδομαδιαίο `Aithra-*.apk`. Τρέχουσα δημόσια έκδοση: **1.7-beta**.
2. Επιβεβαίωσε την ενημέρωση, ή άνοιξε το APK και πάτα **Εγκατάσταση**.
3. Το Android αναβαθμίζει το Aithra **επί τόπου**. Μένουν σελιδοδείκτες, Speed Dial, θέματα και ρυθμίσεις.

Όλες οι εκδόσεις έχουν το ίδιο package ID και την ίδια υπογραφή, οπότε η νέα εγκαθίσταται πάνω στην προηγούμενη. Δεν χρειάζεται απεγκατάσταση.

### Εγκατάσταση σε Android

1. **Κατέβασε** το `Aithra-1.7-beta.apk` στο κινητό Android από τον άμεσο σύνδεσμο λήψης.
2. **Άνοιξε** το αρχείο από τις Λήψεις του browser ή από την εφαρμογή **Αρχεία**.
3. Αν το Android εμφανίσει *«Για την ασφάλειά σας, το τηλέφωνό σας δεν επιτρέπεται να εγκαθιστά άγνωστες εφαρμογές από αυτή την πηγή»*, πάτα **Ρυθμίσεις** και ενεργοποίησε **Να επιτρέπεται από αυτή την πηγή**.
4. Επίστρεψε και πάτα **Εγκατάσταση**.
5. Επειδή το Aithra διανέμεται εκτός Google Play, το Play Protect μπορεί να εμφανίσει *«Το Play Protect δεν αναγνωρίζει τον προγραμματιστή αυτής της εφαρμογής»*. Πάτα **Περισσότερες λεπτομέρειες** → **Εγκατάσταση ούτως ή άλλως**.
6. Προαιρετικός έλεγχος ακεραιότητας σε υπολογιστή:

```bash
sha256sum Aithra-1.7-beta.apk
```

Το σωστό SHA-256 είναι `7f54168b5aef94a480bf6b707ae42bf561e9527233ab2639e4cef8cc9a85779d`.

7. Για εβδομαδιαία ενημέρωση από την **1.5-beta**: χρησιμοποίησε **Ρυθμίσεις → Σχετικά → Έλεγχος ενημερώσεων**, ή κατέβασε το νέο APK και πάτα **Εγκατάσταση**. Το Android αναβαθμίζει το Aithra και κρατά σελιδοδείκτες, Speed Dial και θέματα. Ο ενσωματωμένος μηχανισμός ρωτά πάντα πριν από τη λήψη, επαληθεύει το SHA-256 και παραδίδει το APK στον εγκαταστάτη του Android.

Αν κάτι πάει στραβά, δες την αντιμετώπιση προβλημάτων στο **[INSTALL_ANDROID.md](INSTALL_ANDROID.md)**.

### Δυνατότητες

#### Κρυπτογραφημένο αντίγραφο ασφαλείας εκτός σύνδεσης (`.aithra`)

Από την **1.6-beta**, το Aithra εξάγει και επαναφέρει αντίγραφο ασφαλείας **AES-256-GCM**:

- Τύπος αρχείου: **`.aithra`**
- Παραγωγή κλειδιού: **PBKDF2-HMAC-SHA256** με **120.000 επαναλήψεις**
- Επαναφορά με **Συγχώνευση** (συνδυασμός με τα δεδομένα του κινητού) ή **Αντικατάσταση**
- Το αρχείο μένει στη συσκευή ή σε αποθηκευτικό χώρο που επιλέγεις. Δεν ανεβαίνει σε server του προγραμματιστή.

#### Τοπική μεταφορά μέσω Wi-Fi χωρίς server

Μεταφορά δεδομένων Aithra στο ίδιο Wi-Fi, χωρίς cloud του Aithra:

- Σύζευξη με **PIN 6 ψηφίων** και **κωδικό QR**
- **Κινητό προς κινητό** (Android προς Android) και **κινητό προς υπολογιστή** μέσω browser
- Η τοπική συνεδρία **σταματά αυτόματα μετά από 5 λεπτά**

#### Τοπικό κρυπτογραφημένο θησαυροφυλάκιο κωδικών

- Οι κωδικοί μένουν σε **τοπικό κρυπτογραφημένο θησαυροφυλάκιο** με **Android Keystore AES-256-GCM**
- Η **αυτόματη συμπλήρωση Android WebView** συμπληρώνει αποθηκευμένες συνδέσεις
- Τα δεδομένα του θησαυροφυλακίου δεν στέλνονται σε server του προγραμματιστή

- **Ασπίδες ιδιωτικότητας:** αποκλεισμός διαφημίσεων και trackers εκτός σύνδεσης, μόνο HTTPS, αποκλεισμός cookies τρίτων, προστασία WebRTC, anti-fingerprinting, ιδιωτικές καρτέλες, βιομετρικό κλείδωμα.
- **Αποκλεισμός διαφημίσεων στο YouTube:** δικτυακός αποκλεισμός, καθαρισμός JSON του player και αυτόματη παράλειψη / σίγαση αν εμφανιστεί pre-roll.
- **Speed Dial:** πλακίδια αγαπημένων στην αρχική, κουμπί «+», παρατεταμένο πάτημα για μετονομασία, διαγραφή ή μετακίνηση.
- **Θέματα Material 3:** Φωτεινό / Σκούρο / Αυτόματο και οκτώ χρώματα (Αυγή, Μέντα, Λεβάντα, Άμμος, Μεσάνυχτα, Ωκεανός, Αμέθυστος, Γραφίτης OLED).
- **Λειτουργία ανάγνωσης**, εύρεση στη σελίδα, desktop mode και σκούρες σελίδες.
- **Εισαγωγή / εξαγωγή σελιδοδεικτών** σε HTML (συμβατό με Chrome / Firefox / Brave) και JSON.
- **Ενσωματωμένος μηχανισμός ενημερώσεων από το GitHub:** αυτόματος έλεγχος του `Thanos1312/Aithra` το πολύ μία φορά ανά 24 ώρες, χειροκίνητος έλεγχος στις *Ρυθμίσεις → Σχετικά*, επιβεβαίωση πριν από κάθε λήψη, επαλήθευση SHA-256 και παράδοση στον εγκαταστάτη του Android.
- **Android 8.0+** (API 26–34), μηχανή Android System WebView.

### Please Donate

<div align="center">

**[Please Donate ❤️](https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR)**

Το **Aithra είναι 100% δωρεάν**. Χωρίς διαφημίσεις. Χωρίς tracking.

Αν σε βοηθά, μια μικρή δωρεά μέσω PayPal στηρίζει τις εβδομαδιαίες ενημερώσεις.

**[https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR](https://www.paypal.com/donate/?business=thanos1312%40gmail.com&currency_code=EUR)**

</div>
