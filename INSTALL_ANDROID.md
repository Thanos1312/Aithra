# Install Aithra on Android

Quick reference for installing and updating **Aithra Browser v1.5 Beta**.

**[English](#english)** · **[Ελληνικά](#ελληνικά)**

| | |
|---|---|
| Direct APK | [Aithra-1.5-beta.apk](https://focus-nest-studio.vercel.app/downloads/Aithra-1.5-beta.apk) (3.70 MB / 3,883,917 bytes) |
| Mirror | [Google Drive](https://drive.google.com/file/d/1X1CSFknl3uDYK93UdzeCmOElTa4YVy6p/view?usp=drivesdk) |
| Package ID | `com.thanos.aithra` |
| Version | `1.5-beta` (`versionCode 6`) |
| Android | 8.0+ (API 26–34) |
| Signature | APK Signature Scheme v2 verified |
| SHA-256 | `9cc38ae2d3cd288b1bfdf044028e1e68e489870e005315f69210246631e6f4d9` |

Aithra is **not** on Google Play. You install the APK yourself.

---

## English

### First install

1. Download `Aithra-1.5-beta.apk` on your Android phone.  
   Direct: [https://focus-nest-studio.vercel.app/downloads/Aithra-1.5-beta.apk](https://focus-nest-studio.vercel.app/downloads/Aithra-1.5-beta.apk)  
   Mirror: [Google Drive](https://drive.google.com/file/d/1X1CSFknl3uDYK93UdzeCmOElTa4YVy6p/view?usp=drivesdk)
2. Open the downloaded file from your browser’s **Downloads** or the **Files** app.
3. When Android shows *“For your security, your phone isn’t allowed to install unknown apps from this source”*, tap **Settings** → enable **Allow from this source**.
4. Return and tap **Install**.
5. Google Play Protect may show *“Play Protect doesn’t recognize this app’s developer”* because Aithra is distributed independently outside Google Play. Tap **More details** → **Install anyway**.
6. Optional integrity check on a computer:

```bash
sha256sum Aithra-1.5-beta.apk
```

Expected SHA-256:

```text
9cc38ae2d3cd288b1bfdf044028e1e68e489870e005315f69210246631e6f4d9
```

### Weekly updates

**New updates arrive every week** (YouTube ad-blocking filter maintenance, privacy improvements, bug fixes, and UI polish).

From **1.5-beta**, Aithra can check `Thanos1312/Aithra` automatically at most once every 24 hours, or you can tap **Settings → About → Check for updates**. The app always asks before downloading, verifies SHA-256, and then hands the APK to Android’s installer.

To update manually:

1. Download the new weekly APK.
2. Open it and tap **Install**.
3. Android upgrades Aithra in place. Bookmarks, Speed Dial, themes, and settings stay intact.

Do **not** uninstall first. Every public build uses package ID `com.thanos.aithra` and the same signing key.

### Troubleshooting

| Problem | What to do |
|---|---|
| Direct download fails | Use the [Google Drive mirror](https://drive.google.com/file/d/1X1CSFknl3uDYK93UdzeCmOElTa4YVy6p/view?usp=drivesdk). |
| “Unknown apps” blocked | Open the prompt → **Settings** → **Allow from this source**, then install again. On some phones: **Settings → Apps → Special access → Install unknown apps**. |
| Play Protect warning | **More details** → **Install anyway**. Confirm the SHA-256 if you want an extra check. |
| “App not installed” | The file may be incomplete — download again and compare SHA-256. If an older unofficial build is present with a different signature, export bookmarks first, uninstall that build, then install this APK. |
| Parse error / corrupt package | Delete the APK, download it again, and verify the hash. |
| SHA-256 does not match | Do not install that file. Download again from the direct link or the mirror. |
| Update did not keep data | Confirm you installed over the existing app and did not uninstall. Package ID must be `com.thanos.aithra`. |
| Need Android version | Aithra requires Android 8.0 or newer. |

After install, open Aithra from the app drawer. Search, Speed Dial, and privacy shields are on the home screen.

Back to the project overview: **[README.md](README.md)** · Version history: **[CHANGELOG.md](CHANGELOG.md)**

If Aithra is useful, **[Please Donate ❤️](https://revolut.me/giouva)**. It is 100% free, with no ads and no tracking.

---

## Ελληνικά

### Πρώτη εγκατάσταση

1. Κατέβασε το `Aithra-1.5-beta.apk` στο κινητό Android.  
   Άμεση λήψη: [https://focus-nest-studio.vercel.app/downloads/Aithra-1.5-beta.apk](https://focus-nest-studio.vercel.app/downloads/Aithra-1.5-beta.apk)  
   Καθρέφτης: [Google Drive](https://drive.google.com/file/d/1X1CSFknl3uDYK93UdzeCmOElTa4YVy6p/view?usp=drivesdk)
2. Άνοιξε το αρχείο από τις **Λήψεις** του browser ή από την εφαρμογή **Αρχεία**.
3. Όταν το Android εμφανίσει *«Για την ασφάλειά σας, το τηλέφωνό σας δεν επιτρέπεται να εγκαθιστά άγνωστες εφαρμογές από αυτή την πηγή»*, πάτα **Ρυθμίσεις** → ενεργοποίησε **Να επιτρέπεται από αυτή την πηγή**.
4. Επίστρεψε και πάτα **Εγκατάσταση**.
5. Το Google Play Protect μπορεί να εμφανίσει *«Το Play Protect δεν αναγνωρίζει τον προγραμματιστή αυτής της εφαρμογής»*, επειδή το Aithra διανέμεται ανεξάρτητα, εκτός Google Play. Πάτα **Περισσότερες λεπτομέρειες** → **Εγκατάσταση ούτως ή άλλως**.
6. Προαιρετικός έλεγχος ακεραιότητας σε υπολογιστή:

```bash
sha256sum Aithra-1.5-beta.apk
```

Αναμενόμενο SHA-256:

```text
9cc38ae2d3cd288b1bfdf044028e1e68e489870e005315f69210246631e6f4d9
```

### Εβδομαδιαίες ενημερώσεις

**Νέες ενημερώσεις έρχονται κάθε εβδομάδα** (συντήρηση φίλτρων YouTube, βελτιώσεις ιδιωτικότητας, διορθώσεις και γυάλισμα διεπαφής).

Από την **1.5-beta**, το Aithra μπορεί να ελέγξει το `Thanos1312/Aithra` αυτόματα το πολύ μία φορά ανά 24 ώρες, ή μπορείς να πατήσεις **Ρυθμίσεις → Σχετικά → Έλεγχος ενημερώσεων**. Η εφαρμογή ρωτά πάντα πριν από τη λήψη, επαληθεύει το SHA-256 και μετά παραδίδει το APK στον εγκαταστάτη του Android.

Για χειροκίνητη ενημέρωση:

1. Κατέβασε το νέο εβδομαδιαίο APK.
2. Άνοιξέ το και πάτα **Εγκατάσταση**.
3. Το Android αναβαθμίζει το Aithra επί τόπου. Σελιδοδείκτες, Speed Dial, θέματα και ρυθμίσεις μένουν ως έχουν.

**Μην** κάνεις απεγκατάσταση πριν. Όλες οι δημόσιες εκδόσεις έχουν package ID `com.thanos.aithra` και την ίδια υπογραφή.

### Αντιμετώπιση προβλημάτων

| Πρόβλημα | Τι να κάνεις |
|---|---|
| Αποτυγχάνει η άμεση λήψη | Χρησιμοποίησε τον [καθρέφτη στο Google Drive](https://drive.google.com/file/d/1X1CSFknl3uDYK93UdzeCmOElTa4YVy6p/view?usp=drivesdk). |
| Μπλοκάρονται οι «άγνωστες εφαρμογές» | Άνοιξε το μήνυμα → **Ρυθμίσεις** → **Να επιτρέπεται από αυτή την πηγή** και εγκατέστησε ξανά. Σε ορισμένα κινητά: **Ρυθμίσεις → Εφαρμογές → Ειδική πρόσβαση → Εγκατάσταση άγνωστων εφαρμογών**. |
| Προειδοποίηση Play Protect | **Περισσότερες λεπτομέρειες** → **Εγκατάσταση ούτως ή άλλως**. Αν θέλεις επιπλέον έλεγχο, σύγκρινε το SHA-256. |
| «Η εφαρμογή δεν εγκαταστάθηκε» | Το αρχείο μπορεί να είναι ημιτελές — κατέβασέ το ξανά και σύγκρινε το SHA-256. Αν υπάρχει παλιότερη ανεπίσημη έκδοση με άλλη υπογραφή, εξήγαγε πρώτα τους σελιδοδείκτες, απεγκατέστησέ την και μετά εγκατέστησε αυτό το APK. |
| Σφάλμα ανάλυσης / κατεστραμμένο πακέτο | Διέγραψε το APK, κατέβασέ το ξανά και έλεγξε το hash. |
| Το SHA-256 δεν ταιριάζει | Μην εγκαταστήσεις αυτό το αρχείο. Κατέβασέ το ξανά από τον άμεσο σύνδεσμο ή τον καθρέφτη. |
| Η ενημέρωση δεν κράτησε τα δεδομένα | Βεβαιώσου ότι εγκατέστησες πάνω στην υπάρχουσα εφαρμογή και δεν έκανες απεγκατάσταση. Το package ID πρέπει να είναι `com.thanos.aithra`. |
| Έκδοση Android | Το Aithra χρειάζεται Android 8.0 ή νεότερο. |

Μετά την εγκατάσταση, άνοιξε το Aithra από το συρτάρι εφαρμογών. Στην αρχική οθόνη υπάρχουν αναζήτηση, Speed Dial και ασπίδες ιδιωτικότητας.

Πίσω στην επισκόπηση: **[README.md](README.md)** · Ιστορικό εκδόσεων: **[CHANGELOG.md](CHANGELOG.md)**

Αν το Aithra σε βοηθά, **[Please Donate ❤️](https://revolut.me/giouva)**. Είναι 100% δωρεάν, χωρίς διαφημίσεις και χωρίς tracking.
