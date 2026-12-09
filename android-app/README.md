# Investage Android ilovasi (TWA)

Bubblewrap loyihasi. Faqat `twa-manifest.json` commit qilinadi, qolgani shundan qayta yaratiladi.
Do'kon matni va qadamlar: `marketing/play-market/listing.md`.

Vositalar (repo tashqarisida): `C:\Users\Hp\android-tools` (JDK 17, Android SDK, Bubblewrap 1.28.1),
sozlama `~/.bubblewrap/config.json`. Imzo kaliti: `C:\Users\Hp\Documents\investage-keys\` (commit qilinmaydi).

Qayta yig'ish (Git Bash):
1. `twa-manifest.json` da `appVersionCode` ni +1, `appVersionName` ni yangilang.
2. `bubblewrap update --skipVersionUpgrade` (shu papkada).
3. `env -u NoDefaultCurrentDirectoryInExePath bubblewrap build --skipPwaValidation`.
   Parolni log'ga chiqarmaslik uchun imzolashni `apksigner --ks-pass env:KSP` va
   `jarsigner -storepass:env KSP` bilan qo'lda qiling (Bubblewrap xatoda parolni chop etadi).

Play App Signing kaliti SHA-256 sini `public/.well-known/assetlinks.json` ga qo'shishni unutmang.
